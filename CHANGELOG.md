# Changelog

## [4.0.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v3.1.0...v4.0.0) (2026-12-26)


### ⚠ BREAKING CHANGES

* **tool:** BaseTool.toClaudeAgentSdkTool() is removed. Serve tools to the Claude Agent SDK with `await tools.toClaudeAgentSdk()` and pass the result in `mcpServers`.

### Bug Fixes

* **ci:** pass untrusted workflow inputs through env (template injection) ([#395](https://github.com/StackOneHQ/stackone-ai-node/issues/395)) ([79ea763](https://github.com/StackOneHQ/stackone-ai-node/commit/79ea763cc2b8bf37470c21905ab065122d91bd5a))
* **deps:** bump cross-spawn to 7.1.2 ([#419](https://github.com/StackOneHQ/stackone-ai-node/issues/419)) ([d24f661](https://github.com/StackOneHQ/stackone-ai-node/commit/d24f6611310c16bbeab2f25c14c062945b1552d1))
* **deps:** bump hono to 4.13.28 ([#426](https://github.com/StackOneHQ/stackone-ai-node/issues/426)) ([61fe780](https://github.com/StackOneHQ/stackone-ai-node/commit/61fe7803d48eac83c36fad04889039f368e0e003))
* **deps:** bump hono, @hono/node-server and AI SDK dev deps to drop undici ([#421](https://github.com/StackOneHQ/stackone-ai-node/issues/421)) ([ac9994c](https://github.com/StackOneHQ/stackone-ai-node/commit/ac9994cd1daa4c7eddbf411a66bdbf045a155202))
* **deps:** bump vite to 7.3.8 for CVE-2026-140097 ([#423](https://github.com/StackOneHQ/stackone-ai-node/issues/423)) ([fb830cf](https://github.com/StackOneHQ/stackone-ai-node/commit/fb830cf2f835f0a7c2e7d1f831f493a8d3ac3d5e))
* **deps:** resolve open Dependabot alerts in the lockfile ([#411](https://github.com/StackOneHQ/stackone-ai-node/issues/411)) ([ec0493d](https://github.com/StackOneHQ/stackone-ai-node/commit/ec0493d8e9e4aa2bef9f1c1e47ed57f2a7f8bf15))
* **examples:** make the framework examples run end to end ([#405](https://github.com/StackOneHQ/stackone-ai-node/issues/405)) ([3e7b2cc](https://github.com/StackOneHQ/stackone-ai-node/commit/3e7b2cc6cf000f07d0628bd4224922f9f2648acd))
* **tool:** default toOpenAIResponses to non-strict ([#408](https://github.com/StackOneHQ/stackone-ai-node/issues/408)) ([091d23d](https://github.com/StackOneHQ/stackone-ai-node/commit/091d23d498a9247c3f15b09ae839beb7395ace8b))
* **tool:** serve each schema to the Claude Agent SDK and remove toClaudeAgentSdkTool ([#406](https://github.com/StackOneHQ/stackone-ai-node/issues/406)) ([81e1586](https://github.com/StackOneHQ/stackone-ai-node/commit/81e1586d651dfde6131247e27d55166c076759b6))
* **toolset:** keep a timed-out 429 on GET /accounts fatal to a fan-out ([#403](https://github.com/StackOneHQ/stackone-ai-node/issues/403)) ([f5e99c8](https://github.com/StackOneHQ/stackone-ai-node/commit/f5e99c8991e2016a034464a99a97c2b229486fe6))
* **tools:** warn about duplicate tool names once, when a collection is built ([#409](https://github.com/StackOneHQ/stackone-ai-node/issues/409)) ([332be70](https://github.com/StackOneHQ/stackone-ai-node/commit/332be707883c7483a8106fe808fefa968e404acb))


### Performance Improvements

* **types:** use native TypeScript for Vitest checks ([#388](https://github.com/StackOneHQ/stackone-ai-node/issues/388)) ([8e4719b](https://github.com/StackOneHQ/stackone-ai-node/commit/8e4719bee020c0c72b4c60abc4e2f4411b3bf6f4))

## [3.1.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v3.0.0...v3.1.0) (2026-10-29)


### Features

* one search tool and one execute tool spanning the account scope (ENG-3175) ([#389](https://github.com/StackOneHQ/stackone-ai-node/issues/389)) ([8836040](https://github.com/StackOneHQ/stackone-ai-node/commit/8836040af29f8e99008e0f341230fa84ed7c8915))


### Bug Fixes

* **ci:** repair main after the nix flake input update ([#392](https://github.com/StackOneHQ/stackone-ai-node/issues/392)) ([51ffccd](https://github.com/StackOneHQ/stackone-ai-node/commit/51ffccdbfa9f716300de3af3f515e1581dfff13c))

## [3.0.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.10.0...v3.0.0) (2026-10-09)


### ⚠ BREAKING CHANGES

* StackOneRpcTool, RpcExecuteConfig, BinaryDownloadResult and isBinaryDownloadResult are removed. Action results are the server's { isError, result, ... } object rather than the /actions/rpc body. A file action's `result` is the server's single-use { download_url, expires_at, file } instead of bytes, and the call raises StackOneAPIError with status 501 when no link can be issued. The /mcp URL no longer pins param-style=flat_prefixed, so tool argument names follow the server's own param style. dryRun returns { url, method: 'tools/call', name, arguments }.
* RequestBuilder and direct-HTTP execution are removed: ExecuteConfig has no http kind, ParameterLocation is no longer exported, and BaseTool#execute throws unless overridden. BaseTool no longer takes headers and loses getHeaders()/setHeaders() and connector; Tools#getConnectors() is removed. StackOneTool's fifth constructor argument is the account id. StackOneToolSetConfig loses authentication, strict and rpcClient. The constructor throws ToolSetConfigError without an API key. fetchTools() returns fresh tool instances on every call, ordered by account id, and discovers accounts when none is configured.
* AuthenticationConfig and BaseToolSetConfig are no longer exported. Pass apiKey in StackOneToolSetConfig.
* ToolExecution, the execution metadata toAISDK() can attach, no longer carries headers, so it can no longer expose the request credential.
* searchTools(), searchActionNames(), getSearchTool(), SearchTool, the tool_search/tool_execute meta tools, openai({ mode: 'search_and_execute' }) and the search constructor option are removed. Use the server-side search() instead.
* SemanticSearchClient, SemanticSearchError and the SemanticSearchOptions, SemanticSearchResponse and SemanticSearchResult types are no longer exported. search() runs on the server and returns SearchResult objects.
* the SearchMode, SearchToolsOptions, SearchActionNamesOptions and SearchConfig types are no longer exported. Use SearchOptions with search().
* StackOneToolSet#getSearchConfig() and StackOneToolSet#getTools() are removed. For search and execute meta tools, construct the toolset with toolMode: 'search_execute' and call fetchTools().
* DefenderConfig, DefenderMode and DEFAULT_DEFENDER_CONFIG are no longer exported, and the defender option and StackOneToolSet#defenderMode are removed. Configure Defender in the StackOne dashboard.
* createFeedbackTool is no longer exported and fetchTools() no longer appends a tool_feedback tool. Use submitFeedback() or the served stackone_submit_feedback tool.
* **toolsets:** headers a tool call supplies are dropped unless the tool's served schema declares them.
* **tools:** a header argument (an entry of a nested headers object, or a top-level headers_<name> argument) is forwarded only if the served schema declares it in the same form: headers.properties.<name>, any name when headers is an open map (type "object", no properties, and additionalProperties not false), or the headers_<name> property. Authorization, x-account-id and User-Agent are never forwarded as header arguments, even when declared. A top-level headers argument that is not a plain object is dropped unless the served schema declares headers as a non-object field, in which case it is an ordinary argument sent as given. A headers_<name> argument whose value is an array or object is dropped. Every other argument is sent unchanged.
* **toolsets:** Authorization, x-account-id and User-Agent in the headers constructor option are ignored with a warning; the SDK always sets them itself. Use apiKey and accountId/accountIds instead.
* ToolSetError (and so ToolSetConfigError and ToolSetLoadError) now extends StackOneError.
* **errors:** StackOneAPIError no longer appends responseBody.message to its message. Read the server's explanation from error.responseBody.
* **toolsets:** the STACKONE_ACCOUNT_ID environment variable is no longer read. Pass the account id as accountId or accountIds; without one, the toolset discovers every active account linked to the API key.
* **toolsets:** accountId: '' and an empty id in accountIds, execute.accountIds, setAccounts() or a call's accountIds now throw ToolSetConfigError. Before, an empty accountId fell back to STACKONE_ACCOUNT_ID or to account discovery. accountId: process.env.STACKONE_ACCOUNT_ID now throws when the variable is set but empty; pass process.env.STACKONE_ACCOUNT_ID || undefined to discover accounts instead.

### Features

* add search(), execute() and submitFeedback() with session ids ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **errors:** add ToolArgumentsError ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **feedback:** add actionRunId, and send feedback on the lowest account id ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* retry HTTP 429 with Retry-After or backoff, and fail the whole call when a 429 persists ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **retry:** warn when a 429's wait would pass the deadline ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **search:** tag each search hit with its account_id, and apply topK to the merged ranking ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **tool:** preserve root schema keywords in toJsonSchema pass-through ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **tools:** add executeOpenAIToolCalls() ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** send x-end-user-id for non-shared accounts ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** skip non-shared accounts during discovery unless includeNonShared ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** warn when STACKONE_ACCOUNT_ID is set but ignored ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **types:** type execute() and submitFeedback() results as ActionResult ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))


### Bug Fixes

* align error and warning messages with the Python SDK ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **errors:** keep the message StackOneAPIError is given ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **execute:** refuse an action whose connector is linked on more than one account ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **mcp-client:** give the end-user refusal the failed lookup as its cause ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **mcp-client:** keep a retried 429 on record while another request in the session is answered ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **retry:** clear the rate-limit flag once a retry succeeds ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **retry:** report a timeout while retrying a 429 as the 429 ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **tools:** build every adapter from the first tool of each name ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** cache healthy accounts and keep each failure when every account fails ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** fail discovery when every active account is non-shared ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** ignore SDK-owned names in the headers option ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** look up a non-shared account's end user when the API asks for it ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** look up the providers of failed accounts named explicitly before refusing an action ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** re-list only the failed accounts that could serve the action ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** refuse to execute while a matching account failed to list ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** reject an empty account id instead of widening to every account ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** remember when execute()'s provider lookup cannot name a failed account ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** rethrow a rate-limited provider lookup from execute() ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** say shared accounts are used in the STACKONE_ACCOUNT_ID warning ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** stop model-supplied headers from switching tenant ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **tools:** forward only the header arguments a served schema declares ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))


### Code Refactoring

* execute every tool over MCP tools/call ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* rebuild the toolset on the served MCP catalog ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove AuthenticationConfig and BaseToolSetConfig ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove client-side search from the Node SDK ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove getSearchConfig() and getTools() ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove SDK-side defender configuration ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove SemanticSearchClient and its types ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove the client-side feedback tool ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove the client-side search option types ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* remove ToolExecution#headers ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* root every SDK error at StackOneError ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))
* **toolsets:** stop reading STACKONE_ACCOUNT_ID ([c41b100](https://github.com/StackOneHQ/stackone-ai-node/commit/c41b1009b10287057ac72070f69ee147fad3be6b))

## [2.10.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.9.2...v2.10.0) (2026-07-27)


### Features

* **ENG-733:** support flat_prefixed MCP param style ([#376](https://github.com/StackOneHQ/stackone-ai-node/issues/376)) ([8957a57](https://github.com/StackOneHQ/stackone-ai-node/commit/8957a576aabad93784929f31336f1c2b9de2ba4d))

## [2.9.2](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.9.1...v2.9.2) (2026-07-07)


### Bug Fixes

* lazy-load optional ai peer ([#372](https://github.com/StackOneHQ/stackone-ai-node/issues/372)) ([e7e944d](https://github.com/StackOneHQ/stackone-ai-node/commit/e7e944dd83528e5b4b6badfb089c3f403bc81e76))
* ship dual ESM/CJS output for Node16 consumers ([#373](https://github.com/StackOneHQ/stackone-ai-node/issues/373)) ([b1739b1](https://github.com/StackOneHQ/stackone-ai-node/commit/b1739b14266ce82eb6ee40783f7c5a2dbf0778ec))

## [2.9.1](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.9.0...v2.9.1) (2026-06-03)


### Bug Fixes

* **tools:** handle binary file downloads in tool execution ([#370](https://github.com/StackOneHQ/stackone-ai-node/issues/370)) ([1f18d40](https://github.com/StackOneHQ/stackone-ai-node/commit/1f18d404b5fd81499e1430bc8f472b5c380f3cac))

## [2.9.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.8.1...v2.9.0) (2026-05-14)


### Features

* **ENG-130:** add defender config option to StackOneToolSet ([#328](https://github.com/StackOneHQ/stackone-ai-node/issues/328)) ([f3311b5](https://github.com/StackOneHQ/stackone-ai-node/commit/f3311b51870bfc7416dc7a1bf946073642f65d9b))

## [2.8.1](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.8.0...v2.8.1) (2026-04-27)


### Bug Fixes

* **toolsets:** prevent x-account-id leak across concurrent fetchTools ([#367](https://github.com/StackOneHQ/stackone-ai-node/issues/367)) ([600b792](https://github.com/StackOneHQ/stackone-ai-node/commit/600b792f78d001d8ce05f6a89d8708ac3118b9d7))

## [2.8.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.7.0...v2.8.0) (2026-04-20)


### Features

* **examples:** streamline examples, relocate tests, standardize auth, migrate to Workday ([#361](https://github.com/StackOneHQ/stackone-ai-node/issues/361)) ([6539be3](https://github.com/StackOneHQ/stackone-ai-node/commit/6539be3bb82f0ef2e464454e76de2777d393f011))

## [2.7.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.6.0...v2.7.0) (2026-04-14)


### Features

* **search-optimization:** cache fetchTools results and ToolIndex across calls ([#359](https://github.com/StackOneHQ/stackone-ai-node/issues/359)) ([91acc15](https://github.com/StackOneHQ/stackone-ai-node/commit/91acc1571f81b65a97a9c90e1c4095bb17b22ca9))

## [2.6.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.5.1...v2.6.0) (2026-04-07)


### Features

* Include available connectors in search/execute tool descriptions ([#355](https://github.com/StackOneHQ/stackone-ai-node/issues/355)) ([9e731c2](https://github.com/StackOneHQ/stackone-ai-node/commit/9e731c29e1525a38de103541e42bbe7b32fca79c))

## [2.5.1](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.5.0...v2.5.1) (2026-03-26)


### Bug Fixes

* **search:** fall back to local search when semantic results don't match MCP tools ([#352](https://github.com/StackOneHQ/stackone-ai-node/issues/352)) ([55723cc](https://github.com/StackOneHQ/stackone-ai-node/commit/55723cc0b22956b96ecb7a7bb39fe487f5225207))

## [2.5.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.4.0...v2.5.0) (2026-03-25)


### Features

* **search-tools:** LLM-driven search and execute and new API ([#325](https://github.com/StackOneHQ/stackone-ai-node/issues/325)) ([e06602b](https://github.com/StackOneHQ/stackone-ai-node/commit/e06602b5864eae21250209f1088b1a4aeb6b8cec))

## [2.4.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.3.0...v2.4.0) (2026-03-06)


### Features

* add tool search with semantic, local, and auto search modes   ([#322](https://github.com/StackOneHQ/stackone-ai-node/issues/322)) ([feefdc5](https://github.com/StackOneHQ/stackone-ai-node/commit/feefdc53522286f91e9d0feafc8b15ff17e413bf))

## [2.3.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.2.0...v2.3.0) (2026-01-29)


### Performance Improvements

* **ci:** switch to nix-quick-install-action for faster CI ([#298](https://github.com/StackOneHQ/stackone-ai-node/issues/298)) ([6e82978](https://github.com/StackOneHQ/stackone-ai-node/commit/6e829783aa00c052d09026fbb51e9229d958cf6f))
* **ci:** use nix profile install instead of nix develop ([#295](https://github.com/StackOneHQ/stackone-ai-node/issues/295)) ([86bf01d](https://github.com/StackOneHQ/stackone-ai-node/commit/86bf01da9e7832a295b3524c57d98b2eff2daf71))


### Miscellaneous Chores

* trigger release 2.3.0 ([#312](https://github.com/StackOneHQ/stackone-ai-node/issues/312)) ([4040567](https://github.com/StackOneHQ/stackone-ai-node/commit/4040567661849600b967d4c946211964e83c44f7))

## [2.2.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.1.0...v2.2.0) (2026-01-08)


### Features

* **tool:** add toClaudeAgentSdk() method for Claude Agent SDK integration [ENG-11770] ([#283](https://github.com/StackOneHQ/stackone-ai-node/issues/283)) ([f02644b](https://github.com/StackOneHQ/stackone-ai-node/commit/f02644b34fe14ff65b01081a1a1f2fb4e1a2c7b4))

## [2.1.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.9...v2.1.0) (2026-01-05)


### Features

* **security:** add gitleaks for secret detection ([#259](https://github.com/StackOneHQ/stackone-ai-node/issues/259)) ([4c89e91](https://github.com/StackOneHQ/stackone-ai-node/commit/4c89e919f537fd30f73f8176a67a53d33c315d31))
* support AI SDK v5 and v6 via unified imports [ENG-11722] ([#269](https://github.com/StackOneHQ/stackone-ai-node/issues/269)) ([043d3b8](https://github.com/StackOneHQ/stackone-ai-node/commit/043d3b8e6522ef0a1e2ff362c3e024960880f2a9))
* **test:** add property-based testing with @fast-check/vitest ([#266](https://github.com/StackOneHQ/stackone-ai-node/issues/266)) ([5d82f23](https://github.com/StackOneHQ/stackone-ai-node/commit/5d82f23c77066b1a37d90dbd67a02c8382419546))


### Bug Fixes

* **toolsets:** remove as StackOneHeaders ([#267](https://github.com/StackOneHQ/stackone-ai-node/issues/267)) ([ad101a3](https://github.com/StackOneHQ/stackone-ai-node/commit/ad101a30b0a52b08e96592d920ccc83bd8dacec8))

## [2.0.9](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.8...v2.0.9) (2025-12-16)


### Bug Fixes

* **toolsets:** add accountIds option to StackOneToolSetConfig ([#252](https://github.com/StackOneHQ/stackone-ai-node/issues/252)) ([33973ed](https://github.com/StackOneHQ/stackone-ai-node/commit/33973edd31c7b16cb55d53b4354069ed76da3d9b))

## [2.0.8](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.7...v2.0.8) (2025-12-15)


### Bug Fixes

* **ci:** revert changes 2.0.5 ~ 2.0.7 ([#246](https://github.com/StackOneHQ/stackone-ai-node/issues/246)) ([91909a2](https://github.com/StackOneHQ/stackone-ai-node/commit/91909a29cdb3131b7bc808722fb636e82856abd8))

## [2.0.7](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.6...v2.0.7) (2025-12-15)


### Bug Fixes

* **ci:** pack ([#244](https://github.com/StackOneHQ/stackone-ai-node/issues/244)) ([21c4a45](https://github.com/StackOneHQ/stackone-ai-node/commit/21c4a452af692bd7a6933453a1c4932ee34489d2))

## [2.0.6](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.5...v2.0.6) (2025-12-15)


### Bug Fixes

* **ci:** remove --provenance ([#242](https://github.com/StackOneHQ/stackone-ai-node/issues/242)) ([86f18bf](https://github.com/StackOneHQ/stackone-ai-node/commit/86f18bfd08c5ac02c64783506f75c39a2c5c0816))

## [2.0.5](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.4...v2.0.5) (2025-12-15)


### Bug Fixes

* **ci:** move install to nix action ([#240](https://github.com/StackOneHQ/stackone-ai-node/issues/240)) ([fe729aa](https://github.com/StackOneHQ/stackone-ai-node/commit/fe729aa6a938a845b321739384ee1bc4e9d090f4))

## [2.0.4](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.3...v2.0.4) (2025-12-15)


### Bug Fixes

* **ci:** latest -&gt; lts ([#238](https://github.com/StackOneHQ/stackone-ai-node/issues/238)) ([2485a97](https://github.com/StackOneHQ/stackone-ai-node/commit/2485a97222182d507433f4a916370dc51fb98923))

## [2.0.3](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.2...v2.0.3) (2025-12-15)


### Bug Fixes

* **release:** enable provence ([#236](https://github.com/StackOneHQ/stackone-ai-node/issues/236)) ([a784cd4](https://github.com/StackOneHQ/stackone-ai-node/commit/a784cd459d13a03daa791e363f56eaeebe43398a))

## [2.0.2](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.1...v2.0.2) (2025-12-15)


### Bug Fixes

* **release:** give permission to create id for publishing ([#234](https://github.com/StackOneHQ/stackone-ai-node/issues/234)) ([dd5b894](https://github.com/StackOneHQ/stackone-ai-node/commit/dd5b894352fc9d2ec45834537c243907404063f4))

## [2.0.1](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.0...v2.0.1) (2025-12-15)


### Bug Fixes

* ignore changelog from oxfmt ([#232](https://github.com/StackOneHQ/stackone-ai-node/issues/232)) ([8ae4480](https://github.com/StackOneHQ/stackone-ai-node/commit/8ae4480306aa132334b2e3e8e4c33003285bab3d))

## [2.0.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v2.0.0...v2.0.0) (2025-12-15)


### ⚠ BREAKING CHANGES

* Remove unused public exports from the SDK
* remove unified API integration and migrate to connector-based naming ([#219](https://github.com/StackOneHQ/stackone-ai-node/issues/219))
* **lint:** Linting rules are now significantly stricter. Code that previously passed Biome's checks may now fail with oxlint's pedantic, correctness, suspicious, performance, and style rule categories all set to error level.
* resolve typecheck errors by upgrading to zod v4 and ai SDK 5.0.108 ([#183](https://github.com/StackOneHQ/stackone-ai-node/issues/183))
* BaseToolSetConfig.stackOneClient is now rpcClient
* bun -> pnpm+vitest && manage deps with flake.nix ([#143](https://github.com/StackOneHQ/stackone-ai-node/issues/143))
* OpenAPI spec imports from src/openapi/ are removed
* **desp:** update openai sdk to v6 and deprecate v4 ([#120](https://github.com/StackOneHQ/stackone-ai-node/issues/120))
* metaRelevantTools() renamed to metaTools() and now returns Promise<Tools>

### Features

* add Anthropic Claude integration ([#208](https://github.com/StackOneHQ/stackone-ai-node/issues/208)) ([08e7ae0](https://github.com/StackOneHQ/stackone-ai-node/commit/08e7ae0450e40f27947619124e00672509af4187))
* add knip for unused code detection ([#174](https://github.com/StackOneHQ/stackone-ai-node/issues/174)) ([9df963d](https://github.com/StackOneHQ/stackone-ai-node/commit/9df963da3582712997564611ef170b78f5e5b6e4))
* add meta tools for dynamic tool discovery and execution ([#84](https://github.com/StackOneHQ/stackone-ai-node/issues/84)) ([e1da427](https://github.com/StackOneHQ/stackone-ai-node/commit/e1da4276a5b00028fdfa6341a4c4d0898d187f88))
* add pkg.pr.new ci ([#58](https://github.com/StackOneHQ/stackone-ai-node/issues/58)) ([4757773](https://github.com/StackOneHQ/stackone-ai-node/commit/4757773d238ea18427c520e83000813f9b376d62))
* add provider and action filtering to fetchTools() ([#124](https://github.com/StackOneHQ/stackone-ai-node/issues/124)) ([71fe4a4](https://github.com/StackOneHQ/stackone-ai-node/commit/71fe4a476e9e07e1348381b9926bacdbb986549f))
* add test coverage reporting with GitHub Pages deployment ([#188](https://github.com/StackOneHQ/stackone-ai-node/issues/188)) ([02a572e](https://github.com/StackOneHQ/stackone-ai-node/commit/02a572ede612db5e26b5f6c510c1b57a84ca050a))
* breaking change ai sdk name and toolset config object ([#14](https://github.com/StackOneHQ/stackone-ai-node/issues/14)) ([ad1f207](https://github.com/StackOneHQ/stackone-ai-node/commit/ad1f2075a1fb9fd9e851577aef78b138ae8f3264))
* build in ci ([#19](https://github.com/StackOneHQ/stackone-ai-node/issues/19)) ([40131d0](https://github.com/StackOneHQ/stackone-ai-node/commit/40131d08fae4f37007cc94be6980be6b2cf6e616))
* check pr title ([#45](https://github.com/StackOneHQ/stackone-ai-node/issues/45)) ([56ce286](https://github.com/StackOneHQ/stackone-ai-node/commit/56ce2867bb2db3c7550eb083f06c8881f9ca85c6))
* error from tools ([#31](https://github.com/StackOneHQ/stackone-ai-node/issues/31)) ([96e6745](https://github.com/StackOneHQ/stackone-ai-node/commit/96e6745da689da313658c881a2e144c238f85274))
* **example:** add interactive CLI demo with @clack/prompts ([#203](https://github.com/StackOneHQ/stackone-ai-node/issues/203)) ([c5c6990](https://github.com/StackOneHQ/stackone-ai-node/commit/c5c699012b4e7260cb799a4fa7e2625bc69dc769))
* **examples:** add TanStack AI and Claude Agent SDK integrations with E2E tests ([#222](https://github.com/StackOneHQ/stackone-ai-node/issues/222)) ([e890de1](https://github.com/StackOneHQ/stackone-ai-node/commit/e890de13e7e59abc77a3c66a441fe3715df5ca2a))
* experimental doc handling ([#50](https://github.com/StackOneHQ/stackone-ai-node/issues/50)) ([366f3ca](https://github.com/StackOneHQ/stackone-ai-node/commit/366f3ca82e6f1acb19c6d62aa180efc4c8e6cdef))
* feedback tool  ([#125](https://github.com/StackOneHQ/stackone-ai-node/issues/125)) ([d943e60](https://github.com/StackOneHQ/stackone-ai-node/commit/d943e603db194646828243a5c7615beaa7c1b5c2))
* init ([468ffea](https://github.com/StackOneHQ/stackone-ai-node/commit/468ffeae1f8ea9ec77637a1451e2040bcbd8adcf))
* introduce MCP-backed dynamic tools ([#114](https://github.com/StackOneHQ/stackone-ai-node/issues/114)) ([ef5efc1](https://github.com/StackOneHQ/stackone-ai-node/commit/ef5efc172a863f692ab7da4573723ba77c9c1c19))
* **lint:** configure unicorn/prefer-top-level-await rule ([#218](https://github.com/StackOneHQ/stackone-ai-node/issues/218)) ([1254196](https://github.com/StackOneHQ/stackone-ai-node/commit/1254196c7c8e063f56993bc1c65b185058c21a8d))
* make AI SDK and OpenAI SDK optional peer dependencies ([#112](https://github.com/StackOneHQ/stackone-ai-node/issues/112)) ([e745640](https://github.com/StackOneHQ/stackone-ai-node/commit/e7456400c585f3dd4c39fa1d9977ecfd1bce225c))
* **meta-tools:** add hybrid BM25 + TF-IDF search strategy ([#122](https://github.com/StackOneHQ/stackone-ai-node/issues/122)) ([46fc31a](https://github.com/StackOneHQ/stackone-ai-node/commit/46fc31acd60b03091b56fffb1486730e57d9ee72))
* npm token ([#5](https://github.com/StackOneHQ/stackone-ai-node/issues/5)) ([1bb9095](https://github.com/StackOneHQ/stackone-ai-node/commit/1bb9095eb27a44888781fa892e68fb751cad2b20))
* readme ai sdk ([#10](https://github.com/StackOneHQ/stackone-ai-node/issues/10)) ([34d39cd](https://github.com/StackOneHQ/stackone-ai-node/commit/34d39cd11619a95572cae063af5813444bad609d))
* remove deprecated OAS-based getTools, migrate to fetchTools only ([#148](https://github.com/StackOneHQ/stackone-ai-node/issues/148)) ([aea526e](https://github.com/StackOneHQ/stackone-ai-node/commit/aea526e859af14c4280453ccd709c7e403e1901d))
* **tool:** add OpenAI Responses API integration ([#206](https://github.com/StackOneHQ/stackone-ai-node/issues/206)) ([1e286cf](https://github.com/StackOneHQ/stackone-ai-node/commit/1e286cfa23eef54c5f81a1fb546586bcd4fe0c7f))
* **toolsets:** add multi-account support for fetchTools ([#118](https://github.com/StackOneHQ/stackone-ai-node/issues/118)) ([926e625](https://github.com/StackOneHQ/stackone-ai-node/commit/926e6256174fe9aee1bdc54469f1cd545c9d706c))
* update oas and add planner docs ([#21](https://github.com/StackOneHQ/stackone-ai-node/issues/21)) ([6dd4269](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd42697b8ea11bc4d62e62a3bab16b34fb49f4a))
* update schema ([#60](https://github.com/StackOneHQ/stackone-ai-node/issues/60)) ([03c9283](https://github.com/StackOneHQ/stackone-ai-node/commit/03c9283ab2169d29f24b0fd1f2c03700ce4500d3))
* use any openapi spec as tools ([#18](https://github.com/StackOneHQ/stackone-ai-node/issues/18)) ([6dd7aeb](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd7aebd1b7b24dfa52abfa6442a336666cedbca))


### Bug Fixes

* add baseURL default ([#164](https://github.com/StackOneHQ/stackone-ai-node/issues/164)) ([83ad198](https://github.com/StackOneHQ/stackone-ai-node/commit/83ad198be6f1482645f933723b76f8d1f2f3e30b))
* building docs ([#4](https://github.com/StackOneHQ/stackone-ai-node/issues/4)) ([c5dc1d2](https://github.com/StackOneHQ/stackone-ai-node/commit/c5dc1d248f9415f4599739410060dcd802872c1b))
* **deps:** move zod from dev to prod catalog ([#230](https://github.com/StackOneHQ/stackone-ai-node/issues/230)) ([176c53f](https://github.com/StackOneHQ/stackone-ai-node/commit/176c53fc3277035fa2f41b88ec80cf7c38f280fe))
* docs action ([#2](https://github.com/StackOneHQ/stackone-ai-node/issues/2)) ([1717c31](https://github.com/StackOneHQ/stackone-ai-node/commit/1717c31a92c557aec023be7e89f19dab6ff10c32))
* docs actions pt2 ([#3](https://github.com/StackOneHQ/stackone-ai-node/issues/3)) ([a9fbbc9](https://github.com/StackOneHQ/stackone-ai-node/commit/a9fbbc91446375b0916aacf5c13a9bdaec082680))
* docs links ([#16](https://github.com/StackOneHQ/stackone-ai-node/issues/16)) ([29fc021](https://github.com/StackOneHQ/stackone-ai-node/commit/29fc021729504db78e11ffc261d9e48bf3dd3c98))
* hook ([#57](https://github.com/StackOneHQ/stackone-ai-node/issues/57)) ([ae92968](https://github.com/StackOneHQ/stackone-ai-node/commit/ae9296898738413ca129cbdc7d415cf58604e1f2))
* implement deep object serialization for nested filter parameters ([#40](https://github.com/StackOneHQ/stackone-ai-node/issues/40)) ([a5c3c1f](https://github.com/StackOneHQ/stackone-ai-node/commit/a5c3c1f1e4aae89e8ce9e75e98e123346969b331))
* **lefthook:** use pnpm ([#217](https://github.com/StackOneHQ/stackone-ai-node/issues/217)) ([e65099b](https://github.com/StackOneHQ/stackone-ai-node/commit/e65099b4eab9d757113d5ddbfb113820f38f0a15))
* **lint:** resolve all oxlint errors ([#193](https://github.com/StackOneHQ/stackone-ai-node/issues/193)) ([15e849f](https://github.com/StackOneHQ/stackone-ai-node/commit/15e849fa645e4df7280efe816bee8fecb1245177))
* name  ([#6](https://github.com/StackOneHQ/stackone-ai-node/issues/6)) ([0952512](https://github.com/StackOneHQ/stackone-ai-node/commit/0952512f14bc23ef34431de9fc7663a948382aba))
* oas location ([#8](https://github.com/StackOneHQ/stackone-ai-node/issues/8)) ([380e495](https://github.com/StackOneHQ/stackone-ai-node/commit/380e49579ccff36f5de3a54aa349d39936add3bb))
* oas location and file upload ([#9](https://github.com/StackOneHQ/stackone-ai-node/issues/9)) ([e514a0f](https://github.com/StackOneHQ/stackone-ai-node/commit/e514a0f2ca484a5a1f3824a88b850ab869a148c0))
* oas regen ([#33](https://github.com/StackOneHQ/stackone-ai-node/issues/33)) ([80a8dbb](https://github.com/StackOneHQ/stackone-ai-node/commit/80a8dbb03e4e2324c351d34cfd7e88eb5058688f))
* **package.json:** add engines ([#182](https://github.com/StackOneHQ/stackone-ai-node/issues/182)) ([ef2189d](https://github.com/StackOneHQ/stackone-ai-node/commit/ef2189d1eb5131652bf651965a18d79dc0ea1035))
* remove an ambiguous keyword(saas) from package.json ([#145](https://github.com/StackOneHQ/stackone-ai-node/issues/145)) ([0e434e3](https://github.com/StackOneHQ/stackone-ai-node/commit/0e434e396777270c90ab7239b7f3e6b6f8832fd0))
* remove dotenv ([#101](https://github.com/StackOneHQ/stackone-ai-node/issues/101)) ([f1e6997](https://github.com/StackOneHQ/stackone-ai-node/commit/f1e6997dc84716d7b96be6415156fa4067315879))
* remove unecessary type assertion ([#111](https://github.com/StackOneHQ/stackone-ai-node/issues/111)) ([5d1502d](https://github.com/StackOneHQ/stackone-ai-node/commit/5d1502d977a5049cfe86704e66a7e4467102e6a7))
* remove unified API integration and migrate to connector-based naming ([#219](https://github.com/StackOneHQ/stackone-ai-node/issues/219)) ([79e0bc2](https://github.com/StackOneHQ/stackone-ai-node/commit/79e0bc2146ed3000374879971ba63042e54d3650))
* rename metaSearchTool ([#94](https://github.com/StackOneHQ/stackone-ai-node/issues/94)) ([e5a7279](https://github.com/StackOneHQ/stackone-ai-node/commit/e5a7279b7a46ad522e65f1e75dcbde58c010e312))
* resolve linting errors in generated OpenAPI files and tests ([#80](https://github.com/StackOneHQ/stackone-ai-node/issues/80)) ([7fd5eea](https://github.com/StackOneHQ/stackone-ai-node/commit/7fd5eea4b5ff19c4c3b119590a52c95175da4fc7))
* resolve type errors and ensure CI fails on errors ([#175](https://github.com/StackOneHQ/stackone-ai-node/issues/175)) ([4d465bf](https://github.com/StackOneHQ/stackone-ai-node/commit/4d465bfe461e7c34343fdc9b15c600ea2fb66544))
* resolve typecheck errors by upgrading to zod v4 and ai SDK 5.0.108 ([#183](https://github.com/StackOneHQ/stackone-ai-node/issues/183)) ([a2a4aaa](https://github.com/StackOneHQ/stackone-ai-node/commit/a2a4aaa4105c6c40d2272b97987c0f0cf5c5812a))
* **rpc:** send x-account-id as HTTP header in RPC requests ([#202](https://github.com/StackOneHQ/stackone-ai-node/issues/202)) ([b3843a5](https://github.com/StackOneHQ/stackone-ai-node/commit/b3843a5765b33767f452d8cca684e2429c5cbc99))
* **test:** stabilise examples ([#90](https://github.com/StackOneHQ/stackone-ai-node/issues/90)) ([015660d](https://github.com/StackOneHQ/stackone-ai-node/commit/015660d430724756da4d106bab1c10dba5d186d4))
* **tooling:** typecheck ([#54](https://github.com/StackOneHQ/stackone-ai-node/issues/54)) ([025ae5c](https://github.com/StackOneHQ/stackone-ai-node/commit/025ae5c2f503e3132fd2bcb5946a38128b701316))
* types ([#13](https://github.com/StackOneHQ/stackone-ai-node/issues/13)) ([076766c](https://github.com/StackOneHQ/stackone-ai-node/commit/076766cc46c7bea8714f3f1aee7db0ff43f89979))
* validate tool_names after whitespace filtering ([#130](https://github.com/StackOneHQ/stackone-ai-node/issues/130)) ([5ea1c04](https://github.com/StackOneHQ/stackone-ai-node/commit/5ea1c04b217b6eed9ef4ac26e7c55e57fd35ca65))


### Miscellaneous Chores

* bun -&gt; pnpm+vitest && manage deps with flake.nix ([#143](https://github.com/StackOneHQ/stackone-ai-node/issues/143)) ([fb77062](https://github.com/StackOneHQ/stackone-ai-node/commit/fb77062f2dd0fd7dbc00f2e62ff2825b4e370b9f))
* **desp:** update openai sdk to v6 and deprecate v4 ([#120](https://github.com/StackOneHQ/stackone-ai-node/issues/120)) ([417ffc5](https://github.com/StackOneHQ/stackone-ai-node/commit/417ffc553725dc005d55f324439117e67c22701e))
* release 0.3.0 ([#88](https://github.com/StackOneHQ/stackone-ai-node/issues/88)) ([bd7c10c](https://github.com/StackOneHQ/stackone-ai-node/commit/bd7c10c11cf0b871e85533315c7543633fa56b1f))
* trigger release 2.0.0 ([#224](https://github.com/StackOneHQ/stackone-ai-node/issues/224)) ([407fe98](https://github.com/StackOneHQ/stackone-ai-node/commit/407fe9845ccc2dcae31f1d5094b9e6b8989856c5))


### Code Refactoring

* flatten client structure and add Zod validation to RPC client ([#168](https://github.com/StackOneHQ/stackone-ai-node/issues/168)) ([53bce87](https://github.com/StackOneHQ/stackone-ai-node/commit/53bce8708ec2f6cdbb6a2bfd18521725caf784da))
* remove unused exports and experimental features ([#221](https://github.com/StackOneHQ/stackone-ai-node/issues/221)) ([e131433](https://github.com/StackOneHQ/stackone-ai-node/commit/e1314333496de79aed06494dccb3314c5b46107d))

## [1.1.1](https://github.com/StackOneHQ/stackone-ai-node/compare/v1.1.0...v1.1.1) (2025-12-04)

### Bug Fixes

- remove an ambiguous keyword(saas) from package.json ([#145](https://github.com/StackOneHQ/stackone-ai-node/issues/145)) ([0e434e3](https://github.com/StackOneHQ/stackone-ai-node/commit/0e434e396777270c90ab7239b7f3e6b6f8832fd0))

## [1.1.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v1.0.0...v1.1.0) (2025-12-03)

### Features

- **meta-tools:** add hybrid BM25 + TF-IDF search strategy ([#122](https://github.com/StackOneHQ/stackone-ai-node/issues/122)) ([46fc31a](https://github.com/StackOneHQ/stackone-ai-node/commit/46fc31acd60b03091b56fffb1486730e57d9ee72))

## [1.0.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v0.3.0...v1.0.0) (2025-10-22)

### ⚠ BREAKING CHANGES

- **desp:** update openai sdk to v6 and deprecate v4 ([#120](https://github.com/StackOneHQ/stackone-ai-node/issues/120))

### Features

- add provider and action filtering to fetchTools() ([#124](https://github.com/StackOneHQ/stackone-ai-node/issues/124)) ([71fe4a4](https://github.com/StackOneHQ/stackone-ai-node/commit/71fe4a476e9e07e1348381b9926bacdbb986549f))
- feedback tool ([#125](https://github.com/StackOneHQ/stackone-ai-node/issues/125)) ([d943e60](https://github.com/StackOneHQ/stackone-ai-node/commit/d943e603db194646828243a5c7615beaa7c1b5c2))
- introduce MCP-backed dynamic tools ([#114](https://github.com/StackOneHQ/stackone-ai-node/issues/114)) ([ef5efc1](https://github.com/StackOneHQ/stackone-ai-node/commit/ef5efc172a863f692ab7da4573723ba77c9c1c19))
- make AI SDK and OpenAI SDK optional peer dependencies ([#112](https://github.com/StackOneHQ/stackone-ai-node/issues/112)) ([e745640](https://github.com/StackOneHQ/stackone-ai-node/commit/e7456400c585f3dd4c39fa1d9977ecfd1bce225c))
- **toolsets:** add multi-account support for fetchTools ([#118](https://github.com/StackOneHQ/stackone-ai-node/issues/118)) ([926e625](https://github.com/StackOneHQ/stackone-ai-node/commit/926e6256174fe9aee1bdc54469f1cd545c9d706c))

### Bug Fixes

- remove dotenv ([#101](https://github.com/StackOneHQ/stackone-ai-node/issues/101)) ([f1e6997](https://github.com/StackOneHQ/stackone-ai-node/commit/f1e6997dc84716d7b96be6415156fa4067315879))
- remove unecessary type assertion ([#111](https://github.com/StackOneHQ/stackone-ai-node/issues/111)) ([5d1502d](https://github.com/StackOneHQ/stackone-ai-node/commit/5d1502d977a5049cfe86704e66a7e4467102e6a7))
- rename metaSearchTool ([#94](https://github.com/StackOneHQ/stackone-ai-node/issues/94)) ([e5a7279](https://github.com/StackOneHQ/stackone-ai-node/commit/e5a7279b7a46ad522e65f1e75dcbde58c010e312))
- **test:** stabilise examples ([#90](https://github.com/StackOneHQ/stackone-ai-node/issues/90)) ([015660d](https://github.com/StackOneHQ/stackone-ai-node/commit/015660d430724756da4d106bab1c10dba5d186d4))
- validate tool_names after whitespace filtering ([#130](https://github.com/StackOneHQ/stackone-ai-node/issues/130)) ([5ea1c04](https://github.com/StackOneHQ/stackone-ai-node/commit/5ea1c04b217b6eed9ef4ac26e7c55e57fd35ca65))

### Miscellaneous Chores

- **desp:** update openai sdk to v6 and deprecate v4 ([#120](https://github.com/StackOneHQ/stackone-ai-node/issues/120)) ([417ffc5](https://github.com/StackOneHQ/stackone-ai-node/commit/417ffc553725dc005d55f324439117e67c22701e))

## [0.3.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v0.2.0...v0.3.0) (2025-08-19)

### ⚠ BREAKING CHANGES

- metaRelevantTools() renamed to metaTools() and now returns Promise<Tools>

### Features

- add meta tools for dynamic tool discovery and execution ([#84](https://github.com/StackOneHQ/stackone-ai-node/issues/84)) ([e1da427](https://github.com/StackOneHQ/stackone-ai-node/commit/e1da4276a5b00028fdfa6341a4c4d0898d187f88))
- add pkg.pr.new ci ([#58](https://github.com/StackOneHQ/stackone-ai-node/issues/58)) ([4757773](https://github.com/StackOneHQ/stackone-ai-node/commit/4757773d238ea18427c520e83000813f9b376d62))
- update schema ([#60](https://github.com/StackOneHQ/stackone-ai-node/issues/60)) ([03c9283](https://github.com/StackOneHQ/stackone-ai-node/commit/03c9283ab2169d29f24b0fd1f2c03700ce4500d3))

### Bug Fixes

- hook ([#57](https://github.com/StackOneHQ/stackone-ai-node/issues/57)) ([ae92968](https://github.com/StackOneHQ/stackone-ai-node/commit/ae9296898738413ca129cbdc7d415cf58604e1f2))
- resolve linting errors in generated OpenAPI files and tests ([#80](https://github.com/StackOneHQ/stackone-ai-node/issues/80)) ([7fd5eea](https://github.com/StackOneHQ/stackone-ai-node/commit/7fd5eea4b5ff19c4c3b119590a52c95175da4fc7))
- **tooling:** typecheck ([#54](https://github.com/StackOneHQ/stackone-ai-node/issues/54)) ([025ae5c](https://github.com/StackOneHQ/stackone-ai-node/commit/025ae5c2f503e3132fd2bcb5946a38128b701316))

### Miscellaneous Chores

- release 0.3.0 ([#88](https://github.com/StackOneHQ/stackone-ai-node/issues/88)) ([bd7c10c](https://github.com/StackOneHQ/stackone-ai-node/commit/bd7c10c11cf0b871e85533315c7543633fa56b1f))

## [0.2.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v0.1.0...v0.2.0) (2025-06-17)

### Features

- experimental doc handling ([#50](https://github.com/StackOneHQ/stackone-ai-node/issues/50)) ([366f3ca](https://github.com/StackOneHQ/stackone-ai-node/commit/366f3ca82e6f1acb19c6d62aa180efc4c8e6cdef))

## [0.1.0](https://github.com/StackOneHQ/stackone-ai-node/compare/v0.0.14...v0.1.0) (2025-06-11)

### Features

- breaking change ai sdk name and toolset config object ([#14](https://github.com/StackOneHQ/stackone-ai-node/issues/14)) ([ad1f207](https://github.com/StackOneHQ/stackone-ai-node/commit/ad1f2075a1fb9fd9e851577aef78b138ae8f3264))
- build in ci ([#19](https://github.com/StackOneHQ/stackone-ai-node/issues/19)) ([40131d0](https://github.com/StackOneHQ/stackone-ai-node/commit/40131d08fae4f37007cc94be6980be6b2cf6e616))
- check pr title ([#45](https://github.com/StackOneHQ/stackone-ai-node/issues/45)) ([56ce286](https://github.com/StackOneHQ/stackone-ai-node/commit/56ce2867bb2db3c7550eb083f06c8881f9ca85c6))
- error from tools ([#31](https://github.com/StackOneHQ/stackone-ai-node/issues/31)) ([96e6745](https://github.com/StackOneHQ/stackone-ai-node/commit/96e6745da689da313658c881a2e144c238f85274))
- init ([468ffea](https://github.com/StackOneHQ/stackone-ai-node/commit/468ffeae1f8ea9ec77637a1451e2040bcbd8adcf))
- npm token ([#5](https://github.com/StackOneHQ/stackone-ai-node/issues/5)) ([1bb9095](https://github.com/StackOneHQ/stackone-ai-node/commit/1bb9095eb27a44888781fa892e68fb751cad2b20))
- readme ai sdk ([#10](https://github.com/StackOneHQ/stackone-ai-node/issues/10)) ([34d39cd](https://github.com/StackOneHQ/stackone-ai-node/commit/34d39cd11619a95572cae063af5813444bad609d))
- update oas and add planner docs ([#21](https://github.com/StackOneHQ/stackone-ai-node/issues/21)) ([6dd4269](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd42697b8ea11bc4d62e62a3bab16b34fb49f4a))
- use any openapi spec as tools ([#18](https://github.com/StackOneHQ/stackone-ai-node/issues/18)) ([6dd7aeb](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd7aebd1b7b24dfa52abfa6442a336666cedbca))

### Bug Fixes

- building docs ([#4](https://github.com/StackOneHQ/stackone-ai-node/issues/4)) ([c5dc1d2](https://github.com/StackOneHQ/stackone-ai-node/commit/c5dc1d248f9415f4599739410060dcd802872c1b))
- docs action ([#2](https://github.com/StackOneHQ/stackone-ai-node/issues/2)) ([1717c31](https://github.com/StackOneHQ/stackone-ai-node/commit/1717c31a92c557aec023be7e89f19dab6ff10c32))
- docs actions pt2 ([#3](https://github.com/StackOneHQ/stackone-ai-node/issues/3)) ([a9fbbc9](https://github.com/StackOneHQ/stackone-ai-node/commit/a9fbbc91446375b0916aacf5c13a9bdaec082680))
- docs links ([#16](https://github.com/StackOneHQ/stackone-ai-node/issues/16)) ([29fc021](https://github.com/StackOneHQ/stackone-ai-node/commit/29fc021729504db78e11ffc261d9e48bf3dd3c98))
- implement deep object serialization for nested filter parameters ([#40](https://github.com/StackOneHQ/stackone-ai-node/issues/40)) ([a5c3c1f](https://github.com/StackOneHQ/stackone-ai-node/commit/a5c3c1f1e4aae89e8ce9e75e98e123346969b331))
- name ([#6](https://github.com/StackOneHQ/stackone-ai-node/issues/6)) ([0952512](https://github.com/StackOneHQ/stackone-ai-node/commit/0952512f14bc23ef34431de9fc7663a948382aba))
- oas location ([#8](https://github.com/StackOneHQ/stackone-ai-node/issues/8)) ([380e495](https://github.com/StackOneHQ/stackone-ai-node/commit/380e49579ccff36f5de3a54aa349d39936add3bb))
- oas location and file upload ([#9](https://github.com/StackOneHQ/stackone-ai-node/issues/9)) ([e514a0f](https://github.com/StackOneHQ/stackone-ai-node/commit/e514a0f2ca484a5a1f3824a88b850ab869a148c0))
- oas regen ([#33](https://github.com/StackOneHQ/stackone-ai-node/issues/33)) ([80a8dbb](https://github.com/StackOneHQ/stackone-ai-node/commit/80a8dbb03e4e2324c351d34cfd7e88eb5058688f))
- types ([#13](https://github.com/StackOneHQ/stackone-ai-node/issues/13)) ([076766c](https://github.com/StackOneHQ/stackone-ai-node/commit/076766cc46c7bea8714f3f1aee7db0ff43f89979))

## [0.0.14](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.13...ai-v0.0.14) (2025-04-04)

### Bug Fixes

- oas regen ([#33](https://github.com/StackOneHQ/stackone-ai-node/issues/33)) ([80a8dbb](https://github.com/StackOneHQ/stackone-ai-node/commit/80a8dbb03e4e2324c351d34cfd7e88eb5058688f))

## [0.0.13](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.12...ai-v0.0.13) (2025-03-24)

### Features

- error from tools ([#31](https://github.com/StackOneHQ/stackone-ai-node/issues/31)) ([96e6745](https://github.com/StackOneHQ/stackone-ai-node/commit/96e6745da689da313658c881a2e144c238f85274))

## [0.0.12](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.11...ai-v0.0.12) (2025-03-24)

### Features

- breaking change ai sdk name and toolset config object ([#14](https://github.com/StackOneHQ/stackone-ai-node/issues/14)) ([ad1f207](https://github.com/StackOneHQ/stackone-ai-node/commit/ad1f2075a1fb9fd9e851577aef78b138ae8f3264))
- build in ci ([#19](https://github.com/StackOneHQ/stackone-ai-node/issues/19)) ([40131d0](https://github.com/StackOneHQ/stackone-ai-node/commit/40131d08fae4f37007cc94be6980be6b2cf6e616))
- init ([468ffea](https://github.com/StackOneHQ/stackone-ai-node/commit/468ffeae1f8ea9ec77637a1451e2040bcbd8adcf))
- npm token ([#5](https://github.com/StackOneHQ/stackone-ai-node/issues/5)) ([1bb9095](https://github.com/StackOneHQ/stackone-ai-node/commit/1bb9095eb27a44888781fa892e68fb751cad2b20))
- readme ai sdk ([#10](https://github.com/StackOneHQ/stackone-ai-node/issues/10)) ([34d39cd](https://github.com/StackOneHQ/stackone-ai-node/commit/34d39cd11619a95572cae063af5813444bad609d))
- update oas and add planner docs ([#21](https://github.com/StackOneHQ/stackone-ai-node/issues/21)) ([6dd4269](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd42697b8ea11bc4d62e62a3bab16b34fb49f4a))
- use any openapi spec as tools ([#18](https://github.com/StackOneHQ/stackone-ai-node/issues/18)) ([6dd7aeb](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd7aebd1b7b24dfa52abfa6442a336666cedbca))

### Bug Fixes

- building docs ([#4](https://github.com/StackOneHQ/stackone-ai-node/issues/4)) ([c5dc1d2](https://github.com/StackOneHQ/stackone-ai-node/commit/c5dc1d248f9415f4599739410060dcd802872c1b))
- docs action ([#2](https://github.com/StackOneHQ/stackone-ai-node/issues/2)) ([1717c31](https://github.com/StackOneHQ/stackone-ai-node/commit/1717c31a92c557aec023be7e89f19dab6ff10c32))
- docs actions pt2 ([#3](https://github.com/StackOneHQ/stackone-ai-node/issues/3)) ([a9fbbc9](https://github.com/StackOneHQ/stackone-ai-node/commit/a9fbbc91446375b0916aacf5c13a9bdaec082680))
- docs links ([#16](https://github.com/StackOneHQ/stackone-ai-node/issues/16)) ([29fc021](https://github.com/StackOneHQ/stackone-ai-node/commit/29fc021729504db78e11ffc261d9e48bf3dd3c98))
- name ([#6](https://github.com/StackOneHQ/stackone-ai-node/issues/6)) ([0952512](https://github.com/StackOneHQ/stackone-ai-node/commit/0952512f14bc23ef34431de9fc7663a948382aba))
- oas location ([#8](https://github.com/StackOneHQ/stackone-ai-node/issues/8)) ([380e495](https://github.com/StackOneHQ/stackone-ai-node/commit/380e49579ccff36f5de3a54aa349d39936add3bb))
- oas location and file upload ([#9](https://github.com/StackOneHQ/stackone-ai-node/issues/9)) ([e514a0f](https://github.com/StackOneHQ/stackone-ai-node/commit/e514a0f2ca484a5a1f3824a88b850ab869a148c0))
- types ([#13](https://github.com/StackOneHQ/stackone-ai-node/issues/13)) ([076766c](https://github.com/StackOneHQ/stackone-ai-node/commit/076766cc46c7bea8714f3f1aee7db0ff43f89979))

## [0.0.10](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.9...ai-v0.0.10) (2025-03-24)

### Features

- breaking change ai sdk name and toolset config object ([#14](https://github.com/StackOneHQ/stackone-ai-node/issues/14)) ([ad1f207](https://github.com/StackOneHQ/stackone-ai-node/commit/ad1f2075a1fb9fd9e851577aef78b138ae8f3264))
- build in ci ([#19](https://github.com/StackOneHQ/stackone-ai-node/issues/19)) ([40131d0](https://github.com/StackOneHQ/stackone-ai-node/commit/40131d08fae4f37007cc94be6980be6b2cf6e616))
- init ([468ffea](https://github.com/StackOneHQ/stackone-ai-node/commit/468ffeae1f8ea9ec77637a1451e2040bcbd8adcf))
- npm token ([#5](https://github.com/StackOneHQ/stackone-ai-node/issues/5)) ([1bb9095](https://github.com/StackOneHQ/stackone-ai-node/commit/1bb9095eb27a44888781fa892e68fb751cad2b20))
- readme ai sdk ([#10](https://github.com/StackOneHQ/stackone-ai-node/issues/10)) ([34d39cd](https://github.com/StackOneHQ/stackone-ai-node/commit/34d39cd11619a95572cae063af5813444bad609d))
- update oas and add planner docs ([#21](https://github.com/StackOneHQ/stackone-ai-node/issues/21)) ([6dd4269](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd42697b8ea11bc4d62e62a3bab16b34fb49f4a))
- use any openapi spec as tools ([#18](https://github.com/StackOneHQ/stackone-ai-node/issues/18)) ([6dd7aeb](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd7aebd1b7b24dfa52abfa6442a336666cedbca))

### Bug Fixes

- building docs ([#4](https://github.com/StackOneHQ/stackone-ai-node/issues/4)) ([c5dc1d2](https://github.com/StackOneHQ/stackone-ai-node/commit/c5dc1d248f9415f4599739410060dcd802872c1b))
- docs action ([#2](https://github.com/StackOneHQ/stackone-ai-node/issues/2)) ([1717c31](https://github.com/StackOneHQ/stackone-ai-node/commit/1717c31a92c557aec023be7e89f19dab6ff10c32))
- docs actions pt2 ([#3](https://github.com/StackOneHQ/stackone-ai-node/issues/3)) ([a9fbbc9](https://github.com/StackOneHQ/stackone-ai-node/commit/a9fbbc91446375b0916aacf5c13a9bdaec082680))
- docs links ([#16](https://github.com/StackOneHQ/stackone-ai-node/issues/16)) ([29fc021](https://github.com/StackOneHQ/stackone-ai-node/commit/29fc021729504db78e11ffc261d9e48bf3dd3c98))
- name ([#6](https://github.com/StackOneHQ/stackone-ai-node/issues/6)) ([0952512](https://github.com/StackOneHQ/stackone-ai-node/commit/0952512f14bc23ef34431de9fc7663a948382aba))
- oas location ([#8](https://github.com/StackOneHQ/stackone-ai-node/issues/8)) ([380e495](https://github.com/StackOneHQ/stackone-ai-node/commit/380e49579ccff36f5de3a54aa349d39936add3bb))
- oas location and file upload ([#9](https://github.com/StackOneHQ/stackone-ai-node/issues/9)) ([e514a0f](https://github.com/StackOneHQ/stackone-ai-node/commit/e514a0f2ca484a5a1f3824a88b850ab869a148c0))
- types ([#13](https://github.com/StackOneHQ/stackone-ai-node/issues/13)) ([076766c](https://github.com/StackOneHQ/stackone-ai-node/commit/076766cc46c7bea8714f3f1aee7db0ff43f89979))

## [0.0.8](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.7...ai-v0.0.8) (2025-03-12)

### Features

- update oas and add planner docs ([#21](https://github.com/StackOneHQ/stackone-ai-node/issues/21)) ([6dd4269](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd42697b8ea11bc4d62e62a3bab16b34fb49f4a))

## [0.0.7](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.6...ai-v0.0.7) (2025-03-10)

### Features

- build in ci ([#19](https://github.com/StackOneHQ/stackone-ai-node/issues/19)) ([40131d0](https://github.com/StackOneHQ/stackone-ai-node/commit/40131d08fae4f37007cc94be6980be6b2cf6e616))

## [0.0.6](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.5...ai-v0.0.6) (2025-03-10)

### Features

- use any openapi spec as tools ([#18](https://github.com/StackOneHQ/stackone-ai-node/issues/18)) ([6dd7aeb](https://github.com/StackOneHQ/stackone-ai-node/commit/6dd7aebd1b7b24dfa52abfa6442a336666cedbca))

### Bug Fixes

- docs links ([#16](https://github.com/StackOneHQ/stackone-ai-node/issues/16)) ([29fc021](https://github.com/StackOneHQ/stackone-ai-node/commit/29fc021729504db78e11ffc261d9e48bf3dd3c98))

## [0.0.5](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.4...ai-v0.0.5) (2025-03-05)

### Features

- breaking change ai sdk name and toolset config object ([#14](https://github.com/StackOneHQ/stackone-ai-node/issues/14)) ([ad1f207](https://github.com/StackOneHQ/stackone-ai-node/commit/ad1f2075a1fb9fd9e851577aef78b138ae8f3264))

## [0.0.4](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.3...ai-v0.0.4) (2025-03-05)

### Features

- readme ai sdk ([#10](https://github.com/StackOneHQ/stackone-ai-node/issues/10)) ([34d39cd](https://github.com/StackOneHQ/stackone-ai-node/commit/34d39cd11619a95572cae063af5813444bad609d))

### Bug Fixes

- types ([#13](https://github.com/StackOneHQ/stackone-ai-node/issues/13)) ([076766c](https://github.com/StackOneHQ/stackone-ai-node/commit/076766cc46c7bea8714f3f1aee7db0ff43f89979))

## [0.0.3](https://github.com/StackOneHQ/stackone-ai-node/compare/ai-v0.0.2...ai-v0.0.3) (2025-03-04)

### Features

- init ([468ffea](https://github.com/StackOneHQ/stackone-ai-node/commit/468ffeae1f8ea9ec77637a1451e2040bcbd8adcf))
- npm token ([#5](https://github.com/StackOneHQ/stackone-ai-node/issues/5)) ([1bb9095](https://github.com/StackOneHQ/stackone-ai-node/commit/1bb9095eb27a44888781fa892e68fb751cad2b20))

### Bug Fixes

- building docs ([#4](https://github.com/StackOneHQ/stackone-ai-node/issues/4)) ([c5dc1d2](https://github.com/StackOneHQ/stackone-ai-node/commit/c5dc1d248f9415f4599739410060dcd802872c1b))
- docs action ([#2](https://github.com/StackOneHQ/stackone-ai-node/issues/2)) ([1717c31](https://github.com/StackOneHQ/stackone-ai-node/commit/1717c31a92c557aec023be7e89f19dab6ff10c32))
- docs actions pt2 ([#3](https://github.com/StackOneHQ/stackone-ai-node/issues/3)) ([a9fbbc9](https://github.com/StackOneHQ/stackone-ai-node/commit/a9fbbc91446375b0916aacf5c13a9bdaec082680))
- name ([#6](https://github.com/StackOneHQ/stackone-ai-node/issues/6)) ([0952512](https://github.com/StackOneHQ/stackone-ai-node/commit/0952512f14bc23ef34431de9fc7663a948382aba))
- oas location ([#8](https://github.com/StackOneHQ/stackone-ai-node/issues/8)) ([380e495](https://github.com/StackOneHQ/stackone-ai-node/commit/380e49579ccff36f5de3a54aa349d39936add3bb))
- oas location and file upload ([#9](https://github.com/StackOneHQ/stackone-ai-node/issues/9)) ([e514a0f](https://github.com/StackOneHQ/stackone-ai-node/commit/e514a0f2ca484a5a1f3824a88b850ab869a148c0))

## [0.0.2](https://github.com/StackOneHQ/stackone-ai-node/compare/stackone-ai-node-v0.0.1...stackone-ai-node-v0.0.2) (2025-03-04)

### Features

- init ([468ffea](https://github.com/StackOneHQ/stackone-ai-node/commit/468ffeae1f8ea9ec77637a1451e2040bcbd8adcf))
- npm token ([#5](https://github.com/StackOneHQ/stackone-ai-node/issues/5)) ([1bb9095](https://github.com/StackOneHQ/stackone-ai-node/commit/1bb9095eb27a44888781fa892e68fb751cad2b20))

### Bug Fixes

- building docs ([#4](https://github.com/StackOneHQ/stackone-ai-node/issues/4)) ([c5dc1d2](https://github.com/StackOneHQ/stackone-ai-node/commit/c5dc1d248f9415f4599739410060dcd802872c1b))
- docs action ([#2](https://github.com/StackOneHQ/stackone-ai-node/issues/2)) ([1717c31](https://github.com/StackOneHQ/stackone-ai-node/commit/1717c31a92c557aec023be7e89f19dab6ff10c32))
- docs actions pt2 ([#3](https://github.com/StackOneHQ/stackone-ai-node/issues/3)) ([a9fbbc9](https://github.com/StackOneHQ/stackone-ai-node/commit/a9fbbc91446375b0916aacf5c13a9bdaec082680))
