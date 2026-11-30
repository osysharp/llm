# Osysharp.Llm — changes

## 3.14.0
(3.13.0 is 3.12.0 released for osy 0.27.0, with no change of its own.)
- A model says which efforts it takes: `LlmModel.Efforts()`, the `LlmEffort` values its provider sends it, lowest first
  (empty when it takes none), and `LlmModel.Thinks()`, whether a call to it thinks (adaptive thinking). A provider
  declares them per model, where the facts live: `ILlmClient.EffortsOf(model)` and `ILlmClient.Thinks(model)`, two members
  with defaults (none, and false), so a provider written before them still compiles and reports that it sends none.
- The answer is what a call does: an effort a model's list leaves out is never sent to it.

## 3.12.0
- `ModelAllowedByOrganization(model)`: whether the organization's model list in force (`AllowedModelsInForce()`) has
  the model on it, read exactly as a call's admission reads it. Only a read: it records, reserves and refuses nothing,
  and every call is still judged at its admission. Answered to whoever may call a model (`UsesModels`).
- `ModelIsOnTheList(allowed, providerModel)` is public, unchanged: how the kit reads a model list (commas or white
  space between entries, an exact id or a prefix ending in `*`, an empty list allows every model).

## 3.11.0
- A cache breakpoint lasts five minutes or an hour (`LlmCacheLifetime.FiveMinutes`, `OneHour`): `LlmMessage.CacheLifetime`,
  `LlmSystemSegment.CacheLifetime` and `LlmRequest.CacheToolsLifetime`. A system segment can ask for a breakpoint of its
  own (`LlmSystemSegment.CacheBreakpoint`), one of the request's four.
- `Llm.Complete` and `Llm.Stream` refuse, before anything is routed, reserved or sent (`ArgumentException`), a request
  that asks for more than four breakpoints or puts one it asks for that lasts an hour after one that lasts five minutes
  (tools, then system, then messages). `CacheOrderProblem(request)` says what is wrong in words, or "". The end of a
  cacheable tier is not judged: the provider places it only where it keeps the order.
- A cache write that lasts five minutes costs 1.25 times `Input` when its price is not said (`LlmPrice.CacheWrite`,
  `SetModelPrice`'s `cacheWrite`), Anthropic's rate; it was `Input`. A price-book row already written keeps its prices;
  set `cacheWrite` to `Input` for a provider that charges nothing more for writes.
- An hour's cache write has its own price: `LlmPrice.CacheWriteHour`, `SetModelPrice(…, cacheWriteHour:)` and the price
  book's `ModelPrice.CacheWriteHour`; twice `Input` when not said (a price-book row from before reads so too). The
  provider reports how many writes last an hour (`LlmResponse.CacheCreationHourTokens`, the same on `MessageComplete`),
  `CostMicros(…, cacheWriteHourTokens)` prices them at that rate, the meter keeps them (`ModelCall.CacheWriteHourTokens`,
  of `CacheWriteTokens`) and a call recorded from elsewhere carries them (`OutsideModelCall.CacheWriteHourTokens`).
- A request that may write the provider's cache reserves its prompt at the cache-write price (the hour's, when a
  breakpoint lasts an hour), not at the input price below it.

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
