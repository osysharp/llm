# Osysharp.Llm — changes

## 5.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `Admit(…)` → `LlmWalk.Admit(…)`
  - `AllowedModelsInForce()` → `LlmModel.AllowedInForce()`
  - `AppDomains(…)` → `LlmServerTool.AppDomains(…)`
  - `BrokenStreamSettled(…)` → `LlmWalk.BrokenStreamSettled(…)`
  - `BudgetChangeReason(…)` → `LlmBudget.ChangeReason(…)`
  - `BudgetSentence(…)` → `LlmHold.BudgetSentence(…)`
  - `BudgetsOf(…)` → `LlmBudget.CoveringScopes(…)`
  - `CacheOrderProblem(…)` → `LlmRequest.CacheOrderProblem(…)`
  - `CachePieces(…)` → `LlmCachePiece.InRequest(…)`
  - `CachingOn(…)` → `LlmCaching.ForModel(…)`
  - `CachingToPrice(…)` → `LlmCaching.ToPrice(…)`
  - `Capitalised(…)` → `LlmRequest.Capitalised(…)`, now internal: the kit's own helper
  - `ChatsOn(…)` → `LlmModel.ChatsOn(…)`
  - `Clamp01(…)` → `LlmResponse.Clamp01(…)`, now internal: the kit's own helper
  - `ClientOn(…)` → `LlmModel.ClientOn(…)`
  - `CompleteWith(…)` → `Llm.CompleteWith(…)`
  - `CostMicros(…)` → `LlmPricePoint.CostMicros(…)`
  - `CurrentRequester()` → `ModelCall.CurrentRequester()`
  - `DecideWith(…)` → `Llm.DecideWith(…)`
  - `DeciderOn(…)` → `LlmModel.DeciderOn(…)`
  - `DecidesOn(…)` → `LlmModel.DecidesOn(…)`
  - `DecisionChatRequest(…)` → `LlmRequest.DecisionChatRequest(…)`
  - `DecisionFrom(…)` → `LlmResponse.DecisionFrom(…)`
  - `DeclaredInputWindowOf(…)` → `ModelPrice.DeclaredInputWindowOf(…)`
  - `Declares(…)` → `LlmTaskFacts.Declares(…)`
  - `DefaultModelKey()` → `LlmKey.DefaultId()`
  - `Dollars(…)` → `LlmSpend.Dollars(…)`
  - `DomainEntries(…)` → `LlmServerTool.DomainEntries(…)`
  - `DomainIsWellFormed(…)` → `LlmServerTool.DomainIsWellFormed(…)`
  - `DomainLine(…)` → `LlmServerTool.DomainLine(…)`
  - `DomainWithin(…)` → `LlmServerTool.DomainWithin(…)`
  - `DomainsBothAllow(…)` → `LlmServerTool.DomainsBothAllow(…)`
  - `EstimateTokens(…)` → `LlmRequest.EstimateTokens(…)`
  - `EveryModelIsScripted()` → `ScriptedModel.EveryModelIsScripted()`
  - `ExtractJson(…)` → `Llm.ExtractJson(…)`
  - `ExtractJsonFrom(…)` → `Llm.ExtractJsonFrom(…)`
  - `ExtractJsonFromFile(…)` → `Llm.ExtractJsonFromFile(…)`
  - `FactsOf(…)` → `LlmTaskFacts.ForRequest(…)`
  - `Failed(…)` → `LlmWalk.Failed(…)`
  - `ForgetModelCallRequester(…)` → `ModelCall.ForgetRequester(…)`
  - `ForgetModelCallsBefore(…)` → `ModelCall.ForgetBefore(…)`
  - `GenerationIsOn()` → `Llm.GenerationIsOn()`
  - `GiveBackOrgTokens(…)` → `LlmOrgUsage.GiveBack(…)`
  - `HeldKey(…)` → `LlmKey.HeldKey(…)`
  - `HostOf(…)` → `LlmServerTool.HostOf(…)`
  - `InputWindowOf(…)` → `ModelPrice.InputWindowOf(…)`
  - `IsJson(…)` → `LlmResponse.IsJson(…)`
  - `IsProvidersOwn(…)` → `LlmContentBlock.IsProvidersOwn(…)`
  - `JsonIn(…)` → `LlmResponse.JsonIn(…)`
  - `KeyFor(…)` → `LlmKey.ForCall(…)`
  - `LastModelMessage(…)` → `LlmMessage.LastFromModel(…)`
  - `LimitSentence(…)` → `LlmHold.LimitSentence(…)`
  - `MeterScopeKinds()` → `ModelCall.MeterScopeKinds()`
  - `MillisSince(…)` → `LlmWalk.MillisSince(…)`, now internal: the kit's own helper
  - `ModelAllowedByOrganization(…)` → `LlmModel.AllowedByOrganization(…)`
  - `ModelCallsInFlightFor(…)` → `ModelCall.InFlightFor(…)`
  - `ModelIsOnTheList(…)` → `LlmModel.IsOnTheList(…)`
  - `ModelNamed(…)` → `LlmModel.Named(…)`
  - `MonthlyTokensInForce()` → `LlmOrgUsage.MonthlyTokensInForce()`
  - `NoneServed(…)` → `LlmWalk.NoneServed(…)`
  - `OutputBound(…)` → `LlmModel.OutputBound(…)`
  - `PeriodOf(…)` → `LlmBudget.PeriodOf(…)`
  - `PriceAt(…)` → `ModelPrice.InForceAt(…)`
  - `PriceOf(…)` → `ModelPrice.InForce(…)`
  - `PricedAt(…)` → `LlmPricePoint.PricedAt(…)`
  - `ProviderCallsWaiting(…)` → `LlmContentBlock.ProviderCallsWaiting(…)`
  - `ProviderWebDomainsInForce()` → `LlmServerTool.WebDomainsInForce()`
  - `ProviderWebToolsInForce()` → `LlmServerTool.WebToolsInForce()`
  - `ReadsTheFiles(…)` → `LlmWalk.ReadsTheFiles(…)`
  - `RecordOutsideModelCall(…)` → `OutsideModelCall.Record(…)`
  - `RefuseOutsideTheList(…)` → `LlmModel.RefuseOutsideTheList(…)`
  - `RemoveBudget(…)` → `LlmBudget.Withdraw(…)`
  - `RequestOf(…)` → `LlmRequest.FromPrompt(…)`
  - `RequireGeneration()` → `Llm.RequireGeneration()`
  - `RequireModelKey(…)` → `LlmKey.RequireHeld(…)`
  - `RequireOwnKeyScope(…)` → `LlmKey.RequireOwnKeyScope(…)`
  - `RequireServerToolsAllowed(…)` → `LlmServerTool.RequireAllowed(…)`
  - `RequireWaitingCallsGoOn(…)` → `LlmServerTool.RequireWaitingCallsGoOn(…)`
  - `RequireWaitingCallsOffered(…)` → `LlmServerTool.RequireWaitingCallsOffered(…)`
  - `ReservedInputTokens(…)` → `LlmWalk.ReservedInputTokens(…)`
  - `ReservedOutputTokens(…)` → `LlmWalk.ReservedOutputTokens(…)`
  - `ReservedPrice(…)` → `LlmPricePoint.ReservedPrice(…)`
  - `ResultOf(…)` → `LlmServerTool.ResultOf(…)`
  - `RouteFor(…)` → `LlmTaskFacts.RouteFor(…)`
  - `RouteOnModels(…)` → `LlmTaskFacts.RouteOnModels(…)`
  - `RouteOrRefuse(…)` → `LlmTaskFacts.RouteOrRefuse(…)`
  - `RunKind(…)` → `LlmCall.RunKind(…)`
  - `RunScope(…)` → `LlmCall.RunScope(…)`
  - `RunScopes()` → `LlmCall.RunScopes()`
  - `RunsTheServerTools(…)` → `LlmWalk.RunsTheServerTools(…)`
  - `Saw(…)` → `LlmStreamSeen.Saw(…)`, internal: the stream's own count
  - `ScopeLine(…)` → `LlmBudget.ScopeLine(…)`
  - `ScopesOf(…)` → `LlmCall.ScopesOf(…)`
  - `ScriptedAnswer(…)` → `ScriptedModel.AnswerFor(…)`
  - `ScriptedDecision(…)` → `ScriptedModel.DecisionFor(…)`
  - `ScriptedStreamEnding(…)` → `ScriptedModel.StreamEnding(…)`
  - `Served(…)` → `LlmWalk.Served(…)`
  - `SetBudget(…)` → `LlmBudget.Set(…)`
  - `SetModelPrice(…)` → `ModelPrice.Set(…)`
  - `SpentAgainst(…)` → `LlmAllowance.SpentAgainst(…)`
  - `SpentFromOutsideIn(…)` → `LlmSpend.SpentFromOutsideIn(…)`
  - `SpentIn(…)` → `LlmSpend.SpentIn(…)`
  - `SpentOn(…)` → `ModelCall.SpentOn(…)`
  - `StabilityRank(…)` → `LlmCachePiece.StabilityRank(…)`
  - `StepDownOrStop(…)` → `LlmTaskFacts.StepDownOrStop(…)`
  - `StreamOf(…)` → `LlmModel.StreamOf(…)`
  - `StreamWith(…)` → `Llm.StreamWith(…)`
  - `TextOf(…)` → `LlmResponse.TextOf(…)`
  - `ToolOfAWaitingCall(…)` → `LlmServerTool.ToolOfAWaitingCall(…)`
  - `ToolsOnlyThroughAgentsInForce()` → `LlmToolDefinition.OnlyThroughAgentsInForce()`
  - `WalkFor(…)` → `LlmWalk.ForRequest(…)`
  - `WindowsForTheRouter()` → `LlmTaskFacts.WindowsForTheRouter()`
  - `WorkflowScope(…)` → `LlmCall.WorkflowScope(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Llm@5;`, then the calls above.

## 4.9.0
- `ILlmClient.SendsServerTools(model, request)`: whether a provider can send `model` the provider's own tools a request
  offers exactly as written — each kind and each list of domains the organization's floor wrote onto it. A provider whose
  tool cannot hold a list as written (too many entries, a path, a model whose search reaches past the list) answers
  false, and the call is passed over before anything is held or sent, then refused `LlmRouteDenied` when no model is
  left, naming what each lacked. The default answers as before: every offered kind is one `ServerToolsOf(model)` lists.
- `LlmModel.SendsServerTools(request)` and `LlmKey.SendsServerToolsOn(providerModel, request)`: the same answer for a
  model's own client and for a key's.
- `ScriptedModel.DomainLists` (true unless said): `false` plays a provider whose web tools take no list of domains.

## 4.8.0
- `LlmRequest.ThinkingShown` (`LlmThinkingShown.Summarized` or `Omitted`): how the model's thinking comes back. Set, a
  provider whose model thinks turns its adaptive thinking on and asks for the thinking shown so. Null, as before: the
  provider's default.
- `LlmStreamEventKind.ThinkingDelta`: the summary's words as they are written (`Delta`), sent only for a request that
  asked for `Summarized` — so a long think shows progress instead of falling silent. The whole thinking block still comes
  as a `ProviderBlock` at its end and is what goes back. A request that asks for nothing streams exactly as before.

## 4.5.0
- `Llm.ReserveFor(promptTokens, answerTokens, model, key = null)`: what a call of that size would hold, with no request
  built — for a settings page that shows a model's or an answer length's reserve. The most a call of that size holds: the
  prompt at the dearest rate its provider may write it to the cache, one round, no provider tools; an answer of 0 is the
  model's `MaxOutputTokens`, a count below 0 is refused `ArgumentException`. The same function the call reserves with,
  so it never drifts from what a call holds. A request offering web search or fetch holds more: ask with the request.
- `LlmKey.EffortsOf(providerModel)` and `LlmKey.Thinks(providerModel)`: for code that holds a key rather than a model,
  the efforts a call on the key sends a model and whether it thinks — the key's client's declaration, as
  `LlmModel.Efforts()` and `Thinks()` answer for a model's own.
- `SetModelPrice` reads the app's models only when the price leaves a cache rate unsaid. A price that says `cacheRead`,
  `cacheWrite` and `cacheWriteHour` may be set anywhere in a unit of work — after an unsaved change the app's models are
  read from (a model a person picks, kept as a row) as well as before it. Before, since 4.3, saving such a change and then
  its price failed with an internal error. A price that leaves a rate unsaid while the app's models cannot be read is
  refused `ConflictException`, saying what to do, and writes nothing.
- `ScriptedModel.Efforts` and `ScriptedModel.Thinking`: the efforts and thinking a test's scripted provider declares.
- `LlmCacheKind.Never`: a provider that caches nothing. Its prompts are reserved at `Input`, whatever the price says a
  write costs, and the cache rates a price leaves unsaid are `Input`. `ScriptedModel.Caching` is how a test's scripted
  provider declares how it caches — `Caching = new LlmCaching { Kind = LlmCacheKind.Never }` for a test that holds work
  to a tight limit. Unsaid, a scripted model still says nothing of a cache, and a prompt is held at the dearest write a
  provider may bill (2 times `Input` unless the price says less), as since 4.0.
- ⚠ Not new, said again because it costs money: since 4.2 a stream that breaks is charged the kit's estimate. **If your
  app charged a broken stream itself, stop**, or the call is charged twice.

## 4.4.0
- A router reads each model's input window from the facts of the call (`LlmTaskFacts.InputWindows`,
  `facts.InputWindowOf(model)`): the kit fills them, for an app that names a router, from `InputWindowOf(model)` — the
  price book, the model's `LlmPrice.InputWindow`, else its provider — so a router never declares a window a second time,
  and a decision replayed from the facts kept on the meter sees the windows it was made with. Osysharp.LlmRouter 1.0
  reads them, and its `RoutedModel.MaxInputTokens` is gone.
- A provider tool call has run only when a result of its id, typed for its tool (`web_fetch` → `web_fetch_tool_result`,
  the block's `ToolName`), comes AFTER it (`ProviderCallsWaiting`). A result placed in front of the call it names, or a
  search's result under a fetch's id, answers nothing: the call is waiting, so the request must go on with the model's turn,
  offer that call's tool and pass the organization's `ProviderWebTools` lock — refused `ArgumentException` or
  `PolicyRefused` before anything is routed, held or sent. Before, such a call passed as one that had run, and only the
  provider's own check (Anthropic's) stood in the way.

## 4.3.0
- A model says which files it reads (`LlmModel.Files()`, `ILlmClient.FilesOf(model)` — a member with a default: none;
  `LlmKey.FilesOf`): `Image` (a picture) and `Document` (a PDF). A request carrying a kind a model does not read is
  never sent to it: the call goes on to the router's next model, and is refused `LlmRouteDenied` before anything is
  held, sent or metered, naming what each model lacked ("Small reads no PDF"), when none reads it. Before, the file went
  out regardless and the provider refused it, or answered without it. `ScriptedModel` reads both unless a test's setup
  says otherwise (`ScriptedModel.Files`).
- What a record calls a piece of a request: `LlmSystemSegment.Name` and `LlmMessage.Name`. Never sent; "" names
  nothing.
- A provider kit moves with it: Osysharp.Models.Anthropic 1.12, OpenAi 1.4 and Gemini 1.4 declare what each model
  reads. A client of the app's own reads no file until it declares `FilesOf`.

## 4.2.0
Nothing an app wrote against 4.1 stops compiling or changes meaning, except what a refused request or a broken stream
now does (below).
- A provider tool call that waits (`ProviderCallsWaiting`) goes on only with ITS tool offered: a waiting web fetch on a
  request that offers web search alone — or a waiting call whose tool is not one a request can offer — is refused
  `ArgumentException` before anything is routed, held or sent. Before, any provider tool offered let it through.
  Calls are told apart by id alone: two `ServerToolUse` blocks under one `ToolUseId` are refused the same way, so a
  call can never pass for another that ran.
- A web fetch is bounded by what is held for it: `LlmServerTool.MaxContentTokens` (5000 when not said) is sent to the
  provider and is what each use is reserved at, so a longer page is cut there. Not on a web search, whose results no
  provider bounds: a search is reserved at 2000 tokens a use and settled at the provider's count.
- A stream that breaks — fails part-way, or ends without `MessageComplete` — is settled at the kit's estimate, never at 0:
  the prompt as the kit counted it for the reservation, at the rate it was reserved at, and the answer (and what the
  provider's tools found) streamed so far, four characters to a token; never more than was reserved. The row says so
  (`ModelCall.Estimated`); the budgets and `SpentOn` count it; the organization's month keeps the reservation.
  `SpentOn` now counts every row that cost something (it counted served rows; every other row costs 0 but these).
  `ScriptedStreamEnding` (`ScriptedEnding.Closed`, `Unclosed`, `Broken`) plays a broken stream in a test.
  ⚠ **If your app charged a broken stream itself** (an estimate of its own against a budget or its own spend record),
  **stop**: the kit now charges it, so it is charged twice.
- Every budget change is kept with who made it and why: `LlmBudgetChange` (scope, subject, window, `Kind` `Set`/`Removed`,
  the limit it became and had, `By`, `Why`, `At`), written by `SetBudget(…, why:)` and `RemoveBudget(…, why:)` alone.
  `ForgetModelCallRequester` takes a person off the changes they made — `By` cleared, `ByErased` set with `ByErasedAt`,
  so the row says a person was erased, never that nobody made it — and deletes the history of a budget naming them.
- A call recorded from elsewhere carries its largest turn: `OutsideModelCall.PeakContextTokens`, kept as
  `ModelCall.PeakContextTokens` (its cache writes, and the hour's of them, it carried already).
- A model's input window, in the price book: `ModelPrice.InputWindow` (`SetModelPrice(…, inputWindow:)`, kept by a new
  price that says nothing of it), `LlmPrice.InputWindow` on the app's declaration, `ILlmClient.InputWindowOf(model)` (a
  member with a default: 0) from the provider — read as one answer, `InputWindowOf(model)`.

## 4.1.0
- `LlmModel.ServerTools()`: the provider's own tools a model runs (`LlmServerToolKind`: web search, web fetch), as its
  provider declares them (`ILlmClient.ServerToolsOf(model)`, a member with a default: none; `LlmKey.ServerToolsOf`).
  `ScriptedModel` runs both.
- What a model says is what a call does: a request offering a kind a model does not run is never sent to it. The call
  goes on to the router's next model, and is refused `LlmRouteDenied`, naming what each model lacked, when none runs
  it — before anything is held, sent or metered. Before, such a request went out regardless, and OpenAI and Gemini
  answered it without the tool.
- `ProviderCallsWaiting(messages)`: the provider tool calls a conversation holds that have not run (a `ServerToolUse`
  with no result). A request holding one goes on with the model's turn: it counts as offering the tool (refused while
  the organization forbids web tools), must still offer a provider tool, and may follow that answer only with nothing
  or one message of tool results alone. Anything else is refused `ArgumentException` before it is sent; the provider
  refused it before. Calls that ran go back unchanged whatever the request offers.
- `LlmCaching.WritesBesidePrompt`: a provider whose kit may settle a written token at its write price on top of that
  token's input price (its usage may report writes beside the prompt's count) says so. Its calls are reserved at
  `Input` plus the dearest write. Without it (the default), nothing changes. OpenAI's kit sets it.

## 4.0.0
Caching by intent: a request says how long each piece is reused, and the provider's kit places the cache.
- `LlmCacheStability` is now `Shared` (the same for every call), `Session` (reused for one conversation or one record's
  work) and `Turn` (this turn's alone), set on the tools (`LlmRequest.ToolsStability`, `Shared` by default), on each
  system segment (`Shared` by default) and on each message (`LlmMessage.Stability`, `Turn` by default). A plain
  `SystemPrompt` is one `Shared` piece.
- ⛔ Most stable first: a request with a less stable piece before a more stable one — tools, then system, then
  messages — is refused with `ArgumentException`, saying which two, before it is routed, reserved or sent
  (`CacheOrderProblem(request)` says it in words).
- `LlmModel.Caching()`: how the model's provider caches it — `Kind` (`None`, `Automatic`, `Explicit`), `Lifetimes`
  (`LlmCacheTerm`: `Minutes`, `WriteFactor`), `MinimumTokens`, `ReadFactor` — declared by the provider
  (`ILlmClient.CachingOf(model)`, a member with a default: `None`).
- A price that does not say what the cache costs takes it from `Caching()`: a read at its `ReadFactor` times input
  (before: at input), writes at their lifetimes' factors. `None` stays conservative: reads at input, writes at 1.25 and
  2 times input. `SetModelPrice` without cache prices takes the same defaults.
- The reservation holds the dearest write a request may make: an automatic cache's write price for any request; for
  marks, the long lifetime's for `Shared` or `Session` content and the short one's for a round of tools; for `None`, the
  dearer of the two on every call, since such a provider may cache by itself. A call to a model built to decide is
  held at input: it is sent no prompt to cache.
- `Llm.ReserveFor(request, model, key = null)`: what a call would reserve for a request on one of the app's models, on
  the key it names, worked out as the call works it out, without sending, holding or recording anything.
- `Llm.Decide<T>` through a chat model now holds and settles the cache reads and writes it reports; it settled them at
  0 before.
- Removed: `LlmMessage.CacheBreakpoint`, `LlmMessage.CacheLifetime`, `LlmSystemSegment.CacheBreakpoint`,
  `LlmSystemSegment.CacheLifetime`, `LlmRequest.CacheTools`, `LlmRequest.CacheToolsLifetime`, the `LlmCacheLifetime`
  enum and the `AgentLevel` / `EntityLevel` / `TurnLevel` members. Moving an app:
  - a segment or message marked `CacheBreakpoint = true` → set its `Stability` (`Shared` or `Session`); the provider
    places the mark;
  - `CacheLifetime = LlmCacheLifetime.OneHour` → nothing: `Shared` and `Session` content is kept for the provider's
    longest lifetime; `FiveMinutes` on content nothing reuses → `Turn`;
  - `CacheTools = true` → nothing (`ToolsStability` is `Shared`); `CacheTools = false` → `ToolsStability = Turn`;
  - `AgentLevel` → `Shared`, `EntityLevel` → `Session`, `TurnLevel` → `Turn`;
  - a request whose levels go up again after going down is refused: order it most stable first.
- A project moves when it bumps the kit: `use Osysharp.Llm@4;`, then the calls above.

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
