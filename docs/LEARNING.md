# Learning notes: ts-etherscan

A small TypeScript wrapper around the Etherscan V2 HTTP API, published to npm, with Jest tests and a gas-spending calculator. It was a first TypeScript library: these notes use it to study API client design, pagination, rate limits, typed responses, BigInt money maths and testing with mocks, including the places where the current code falls short.

## Concept map

```mermaid
flowchart LR
  U[Caller] --> C[EtherscanClient<br/>one method per endpoint]
  C --> F[fetchFromEtherscan<br/>adds apikey, chainid, tag]
  F --> X[axios instance<br/>baseURL v2/api]
  F --> E[status !== '1' → throw]
  C --> P[getAllTransactionsFromWallet<br/>page/offset loop]
  P --> G[calculateGasSpentWei<br/>BigInt sum]
  G --> W[unit converters<br/>wei / gwei / ether]
  T[Jest tests] -.-> W
  T -.-> G
  T -.-> C
```

- **Client config + one shared HTTP instance**: [`src/client/client.ts`](../src/client/client.ts#L3-L22)
- **The single request funnel** (query params, error mapping): [`fetchFromEtherscan`](../src/client/client.ts#L25-L40)
- **Endpoint methods** (thin, one per Etherscan `module`/`action`): [`client.ts`](../src/client/client.ts#L80-L282)
- **Pagination**: [`getAllTransactionsFromWallet`](../src/client/client.ts#L47-L68)
- **Gas maths**: [`src/utils/gas_calculator.ts`](../src/utils/gas_calculator.ts), [`src/utils/unit_converters.ts`](../src/utils/unit_converters.ts)
- **Public surface**: [`src/index.ts`](../src/index.ts), `exports` map in [`package.json`](../package.json)
- **Tests**: [`test/`](../test) (Jest + ts-jest), run in CI by [`.github/workflows/ci.yaml`](../.github/workflows/ci.yaml)

## Flashcards

<details>
<summary><b>Q:</b> Why route every call through one private <code>fetchFromEtherscan</code>?</summary>

**A:** One place for cross-cutting concerns: auth (`apikey`), network (`chainid`), error mapping (`status !== "1"` → throw), and later retries, rate limiting, logging or caching. Each endpoint method stays a 10-line description of its params. It's the "gateway" pattern; the cost is that every call gets the same params, e.g. `tag: "latest"` is sent to every endpoint (L29) whether it uses it or not.
</details>

<details>
<summary><b>Q:</b> What does Etherscan V2's <code>chainid</code> parameter buy you, and how does this client use it?</summary>

**A:** V2 serves many EVM chains from one base URL (`https://api.etherscan.io/v2/api`) with one API key; `chainid` picks the chain (1 = Ethereum mainnet). This client hardcodes `chainid: 1` (L31), so it can't query any other chain yet. Making it a constructor option is a one-line design win.
</details>

<details>
<summary><b>Q:</b> Spot the bug: what happens when you call <code>getTransactionList</code> on a fresh address with no transactions?</summary>

**A:** It throws. Etherscan answers "nothing found" with `status: "0"` and an empty `result` (message "No transactions found"), and `fetchFromEtherscan` treats every `status !== "1"` as an error. So `getAllTransactionsFromWallet` also throws for an empty wallet. Fix: special-case the "no results" message, or return `result` whenever it's an array.
</details>

<details>
<summary><b>Q:</b> How does <code>getAllTransactionsFromWallet</code> paginate, and where does it break?</summary>

**A:** `page = 1, 2, …` with `offset = 10000`, stopping when a page returns fewer than 10,000 rows. Etherscan's account endpoints cap the result window (page × offset ≤ 10,000), so page 2 at offset 10,000 is refused: wallets with more than 10k transactions can't be fully fetched this way. The usual fix is **block-range pagination**: sort ascending, and start the next query at the last block you received (dedupe by hash, since that block may repeat).
</details>

<details>
<summary><b>Q:</b> Offset vs cursor (keyset) pagination: which one does the block-range trick resemble, and why is it better here?</summary>

**A:** It's keyset pagination: "give me rows after key K" (K = block number) instead of "skip N rows". It has no window cap, it's stable when new rows arrive while you page, and the server can seek by index instead of counting. Offset pagination is simpler but can skip or duplicate rows if data changes between pages.
</details>

<details>
<summary><b>Q:</b> Where is rate limiting handled?</summary>

**A:** Nowhere yet. Etherscan limits calls per second and per day for each API key; a burst (like the pagination loop, or `Promise.all` over many addresses) gets refused with `status: "0"`. The client then throws `Etherscan API error: NOTOK`-style messages and drops `result`, which is where Etherscan puts the human-readable reason. Fixes: a token-bucket limiter in `fetchFromEtherscan`, retry with exponential backoff and jitter on rate-limit errors, and include `result` in the error.
</details>

<details>
<summary><b>Q:</b> The README says "fully typed API responses". Are they?</summary>

**A:** Not yet: `fetchFromEtherscan` returns `response.data.result`, which is `any`, and every method inherits that (`getAllTransactionsFromWallet` returns `Promise<any[]>`). Typing it means interfaces per endpoint (e.g. `NormalTx { hash: string; gasUsed: string; … }`; note Etherscan sends numbers as strings) and a generic `fetchFromEtherscan<T>()`. Types are compile-time only, so add runtime validation (e.g. zod) if you don't trust the payload.
</details>

<details>
<summary><b>Q:</b> Spot the logic bug: does <code>calculateGasSpentWei</code> give "gas this wallet paid"?</summary>

**A:** No, for two reasons. (1) It **skips failed transactions** (`isError === "0"` filter), but a reverted transaction still pays for the gas it used. (2) `txlist` returns transactions **to and from** the address; incoming ones were paid for by the sender. Correct: keep transactions where `tx.from` equals the address (case-insensitive), keep failed ones, sum `gasUsed × effective gas price`. Open question: confirm on a known EIP-1559 transaction that `txlist`'s `gasPrice` is the effective price paid.
</details>

<details>
<summary><b>Q:</b> Why are wei amounts <code>bigint</code>, and what does <code>weiToEther</code> lose?</summary>

**A:** 1 ETH = 10¹⁸ wei, far above `Number.MAX_SAFE_INTEGER` (2⁵³ ≈ 9.007 × 10¹⁵), so a JS `number` can't hold exact wei. `weiToEther` does `Number(wei) / 1e18` and rounds: `weiToEther(10n ** 18n + 1n)` returns exactly `1`. Fine for display; never for sums or comparisons. Keep maths in `bigint` and format by splitting `wei / 10n**18n` and `wei % 10n**18n`.
</details>

<details>
<summary><b>Q:</b> <code>BigInt(1e18)</code> is used in the converters. Why is that safe, and when would <code>BigInt(1e23)</code> not be?</summary>

**A:** `1e18` is a double; it's exact because 10¹⁸ = 2¹⁸ × 5¹⁸ and 5¹⁸ fits in the 53-bit mantissa. 5²³ doesn't, so `1e23` is already rounded before `BigInt` sees it: `BigInt(1e23) === 10n ** 23n` is `false`. Write `10n ** 18n` to make exactness obvious. Related: `etherToWei(ether: bigint)` can't express 0.5 ETH at all; real libraries take a decimal string (`parseEther("0.5")`).
</details>

<details>
<summary><b>Q:</b> The constructor error says "Set it in .env". Does the client read <code>.env</code>?</summary>

**A:** No. `dotenv` is a dependency, but nothing imports it and the constructor only reads `config.apiKey`, so `new EtherscanClient()` always throws (as in `examples/get_gas_spent.ts`). For a library, the clean choice is: take the key explicitly, and let the application read the environment (`new EtherscanClient({ apiKey: process.env.ETHERSCAN_API_KEY })`). Libraries shouldn't load `.env` files for their callers.
</details>

<details>
<summary><b>Q:</b> README example 8 imports <code>calculateGasSpentWei</code> from <code>"ts-etherscan/utils"</code>. Does that work?</summary>

**A:** No. The `exports` map sends `./utils` to `dist/utils/unit_converters.js`, which doesn't export `calculateGasSpentWei`; import it from the package root instead. Lesson: the `exports` map is the package's public API, so test it (e.g. a smoke test that imports every documented path from the packed tarball).
</details>

<details>
<summary><b>Q (interview):</b> How do you unit-test an HTTP API client without hitting the network?</summary>

**A:** Inject or intercept the transport: pass an `AxiosInstance` (or a `fetch` function) into the constructor and give tests a fake; or mock the module (`jest.mock("axios")`); or intercept at the HTTP layer (`nock`, MSW). Then assert both directions: the request you built (params, `apikey`, `chainid`) and how you handle each response shape (`status "1"`, "no results", rate-limit, HTTP 5xx). Today `test/client.test.ts` calls the real API with a fake key; behind a proxy it failed for this PR with `Request failed with status code 405` instead of the expected error.
</details>

<details>
<summary><b>Q (interview):</b> Design a production-grade client for a rate-limited third-party API.</summary>

**A:** Typed request/response per endpoint; one transport with timeouts; a client-side rate limiter sized to the plan; retries with exponential backoff + jitter only on retryable errors (429-style, 5xx, timeouts), never on bad input; idempotent reads cached briefly; pagination exposed as an async iterator (`for await (const tx of client.transactions(addr))`); typed errors carrying the server's message; and contract tests against recorded fixtures.
</details>

## Try it yourself

1. **Return `[]` for "No transactions found"** instead of throwing, with a test.
   <details><summary>Hint</summary>Check <code>Array.isArray(data.result)</code> before treating <code>status "0"</code> as an error.</details>
2. **Mock axios in `client.test.ts`** so the suite passes offline.
   <details><summary>Hint</summary>Let the constructor accept an <code>httpClient</code>; in the test pass <code>{ get: jest.fn().mockResolvedValue({ data: { status: "0", message: "NOTOK", result: "Invalid API Key" } }) }</code>.</details>
3. **Fix `calculateGasSpentWei`**: only outgoing transactions, failed ones included.
   <details><summary>Hint</summary>Add an <code>address</code> parameter; compare <code>tx.from.toLowerCase()</code>.</details>
4. **Block-range pagination** as an async generator.
   <details><summary>Hint</summary><code>async function* transactions(addr)</code>: query from <code>startBlock</code>, <code>yield*</code> the page, set <code>startBlock</code> to the last row's <code>blockNumber</code>, skip hashes already seen.</details>
5. **Add a rate limiter + backoff** in `fetchFromEtherscan`.
   <details><summary>Hint</summary>A promise queue that spaces calls by <code>1000 / callsPerSecond</code> ms; on a rate-limit reply wait <code>base * 2 ** attempt + random jitter</code>.</details>

## Go deeper

- [Etherscan API documentation](https://docs.etherscan.io/) (V2 multichain, Accounts module, rate limits)
- [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [MDN: BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
- [Jest: Mock Functions](https://jestjs.io/docs/mock-functions) and [Node.js: package `exports`](https://nodejs.org/api/packages.html#exports)
- AWS Architecture Blog, "Exponential Backoff And Jitter" (Marc Brooker)
- Michael Nygard, *Release It!* (timeouts, retries and circuit breakers)
