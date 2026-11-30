# Osysharp.Llm — changes

## 3.10.0
(3.8.0 and 3.9.0 were published with the source of 3.7.0; this is the first release with these changes.)
- `RequireServerToolsAllowed(tools)`: the organization's web-tools lock and domain list judged for a list of
  `LlmServerTool` before any request is made, refusing (`PolicyRefused`) as a request offering them would be.
- `ScriptedModel` streams a scripted answer's provider blocks (`ProviderBlock` events) and fills
  `MessageComplete.Content` and the web search and fetch counts, as a real provider does.

## 3.7.0
- A request can offer the provider's own web search and web fetch (`LlmRequest.ServerTools`, one `LlmServerTool` each:
  `MaxUses`, `AllowedDomains` or `BlockedDomains`). The answer carries the provider's own blocks (`ServerToolUse`,
  `ServerToolResult`) and the sources its text cites (`LlmContentBlock.CitationsJson`); streamed, they arrive as
  `ProviderBlock` and `Citation` events, and `MessageComplete.Content` holds the whole answer to send back.
- Every use is priced from the price book (`LlmPrice.WebSearch`, `LlmPrice.WebFetch`, per thousand; `SetModelPrice`'s
  `webSearch` and `webFetch`), reserved at `MaxUses` against every budget before anything is sent, and counted on the
  meter (`ModelCall.WebSearches`, `ModelCall.WebFetches`).
- The organization governs them: `LlmSetup.ProviderWebTools` (a lock; off refuses a request that offers one) and
  `LlmSetup.ProviderWebDomains` (a lock; the domains sent stay inside it, and an app can only narrow them).
- A request can say its effort (`LlmRequest.Effort`, `Low` to `Max`); the meter row keeps it (`ModelCall.Effort`). The
  model's thinking comes back as `Thinking` blocks, sent back as they came (`ProviderJson`).
- A block the provider made (`ServerToolUse`, `ServerToolResult`, `Thinking`, `ProviderJson`, `CitationsJson`) is accepted
  only in an `assistant` message; the provider kit sends it back only as a block of a type it makes. A request that goes
  on with a provider tool call the model began counts as offering that tool. One tool of each kind; every domain entry
  must be a domain.
- The provider is handed the kit's own copy of the request: changes the app makes while it reads a stream never reach
  a later round. A paused turn is continued at most twice (`MostProviderContinuations`, which no client field raises),
  each round reserved in advance and stopped before it would pass the reservation (`LlmRequest.ContinuationsAllowed`,
  `LlmRequest.TokensReserved`, written by the kit), each offering only the uses left. The prompt estimate counts
  `ProviderJson` and `CitationsJson`. A model offered web search with no search price is logged as a warning.

## 3.1.0
- Its organization-policy settings name their area from the platform's list (`Area = OrgPolicyArea.Models` and
  `OrgPolicyArea.Agents`), not as text. Needs platform 0.23.0 (`minPlatform "0.23.0"`): an older platform refuses this
  version by its floor.
