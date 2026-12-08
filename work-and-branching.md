---
title: work-and-branching
---
# Let the task determine the work

Some questions need one bounded operation. Others require several source extracts, a comparison of their results, or a child task whose output feeds a parent. A changed condition may require only part of that structure to run again.

Radik uses Radiolaria's runtime mechanisms to connect these pieces. The model proposes meaning and a bounded structure; runtime constructs and owns the **RuntimeExecutionTopology** that will execute it.

**Updated 22 November 2026.** The later controlled Green exercise records a business branch asking a child for a conversion and consuming its answer. The finite `short` / `decomposed` / `nested` adapter below remains the **17 November checkpoint**, pinned at `e8537504`; its two-child, depth-one limit does not describe every later Radik configuration.


## A changed document creates a useful child task

The question is ordinary: how many usable pieces do the two inventory records contain? West reports **6 pieces** and East initially reports **22 pieces**, so the total is **28**.

The amended East record reports **six boxes**. Branch B now needs a conversion before its result can join the total. It asks child **B1** to resolve that quantity. B1 reads **five pieces per box** from the packing sheet and returns it; the parent consumes the conversion and the total becomes **6 + 6 × 5 = 36 pieces**.

A separate clean calculation also gives 36. With the packing sheet withheld, the conversion remains unsupported. The important connection is visible: a child supplies a fact that a real parent calculation consumes.

The recorded exercise used native local work and **eleven controlled role exchanges**. It establishes this nested business task under its tested conditions. It does not establish unlimited width or depth, or guarantee that every live model run will choose the same shape. [Run and inspect the Green example](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task).

## Three route shapes at the 17 November checkpoint

| Route | Shape in the 17 November adapter | Useful distinction |
|-------|------------------------------|--------------------|
| `short` | One bounded native Work handles the task's source-bound product. | A simple task does not need an expanded tree. |
| `decomposed` | Source extraction Work produces outputs consumed by an aggregation Work. | The final product depends on actual upstream outputs. |
| `nested` | A finite parent/child CONTROL review validates an exact Work obligation before the corresponding business Work proceeds. | Actual child review results return through runtime and are bound to the reviewed Work. |

The source defines these alternatives and their constraints. The recorded 17 November interactive observation selected `short`; it is not evidence that the same session also ran every other route.

That checkpoint's nested CONTROL adapter is limited to two children and depth one, with a bounded revision count. Its child cells review the exact Work obligation; this is distinct from arbitrary recursive decomposition of a business question. Those limits describe this implementation profile. They are not the meaning of Radik as a product, nor a claim that Radiolaria's architecture can only represent two branches.

[17 November materialization and runtime use](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_native.py) · [Route construction](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_semantics.py)

## Review has an explicit stopping rule

The 17 November cold informational path calls Orchestrator, then Architect, runs native Work and calls Critic before local acceptance. A refused candidate stops this task; it does not automatically return to an author for another model attempt. That profile's nine model-role attempts remain a cumulative session limit across tasks. The limit is not a universal budget for later Green exercises or station shifts. The finite nested CONTROL review and the common kernel's bounded continuation are separate mechanisms with their own limits.

[17 November role sequence and stopping](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_native.py#L607) · [Critic assessment checks](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_roles.py#L616)

## A dependency must reach a real consumer

If a comparison needs two extracted pieces of evidence, both must reach the comparison operation in the expected form. A convincing final sentence cannot replace a missing mandatory predecessor result.

Typed output bindings identify the field produced by an earlier Work and the input that consumes it. The application can then distinguish a completed computation, an accepted retained result, a refusal and a missing dependency.

```mermaid
flowchart TD
    A["Current source A"] --> X["Extraction Work A"]
    B["Current source B"] --> Y["Extraction Work B"]
    X --> Z["Aggregate actual outputs"]
    Y --> Z
    Z --> R["Local result review"]
```

This diagram illustrates a decomposed dependency pattern. The exact admitted route, sources and limits belong to each task. [Native work bodies](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_work.py).

## What survives when a step fails?

A required missing result blocks the dependent work. Already retained results and their history are not erased merely because a later step fails. If the 17 November application has accepted a result before a subsequent failure, it can retain that result with the explicit status `FAILED_AFTER_ACCEPTANCE`. A round stopped before acceptance remains a different outcome. [Runtime failure handling](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/runtime.py#L355) · [Retained results and task history](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/task_store.py#L472)

The reference architecture also has separately recorded examples of useful partial continuation. In the controlled Workspace profile, the owned audio process was deliberately stopped after four delivered video frames. The affected work was recomputed, and a fresh PLAY command continued video without audio to sixteen frames while the photo result remained unchanged. In the Supplier profile, the permitted Supplier A path progressed while Supplier B remained blocked and shipment remained held. The result retained its `MIXED` status.

These reference profiles have their own evidence: Workspace uses controlled media and owned local processes; Supplier uses a scoped mock payment. They show how declared dependencies and permitted alternatives support useful partial work. They do not establish arbitrary worker-failure recovery in every later application profile. [Workspace evidence](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/docs/showcase/radiolaria_os_v01/chapters/09_workspace.md) · [Supplier evidence](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/docs/showcase/radiolaria_os_v01/chapters/10_cross_case.md#case-supplier-make-the-permitted-part-useful)

The later station checks add a source-bound failure example. In W89, an invalid Critic reference left the case inspectable with earlier receipts retained. In W443, access expired before Critic; waiting issued zero Critic attempts. After same-account sign-in and catalog refresh, one Critic request completed the case, retaining the identities of two earlier role replies and six native returns. These are controlled checks with their own evidence, rather than a claim that every failure is resumable. [Station evidence and scope](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station).

## Horizontal growth and nested growth

Horizontal growth adds related pieces of work: for example, another document that must be examined before a comparison can finish. Nested growth lets a piece of work contain further work, with a result that returns to its parent.

“Dynamic fractal” is an intuitive description of repeated composition. The engineering obligations are concrete: each part needs an identity, bounded inputs, dependencies, an outcome and an accountable contribution to its parent. Limits on work, depth, revisions and model use must remain cumulative as the structure changes.

The controlled Green exercise now gives a concrete observation of task-driven nested business work: B requests B1 and consumes its conversion. Further validation concerns other shapes, limits and failure conditions, together with live work on the released package. A screen should show the works that actually ran and the products their parents consumed. [Readiness conditions](https://github.com/AAkhtanin/radiolaria-radik/wiki/roadmap).

## What U1–U4 mean

U1–U4 name related engineering work steps in the common runtime foundation. They are not four branches, four agents or four permission levels.

| Name | Mechanism developed in that foundation |
|------|----------------------------------------|
| U1 | Typed composition of Work and a common lifecycle for actions, with actual producer outputs feeding consumers |
| U2 | Continuation of the same task from intermediate results, preserving history and enforcing cumulative budgets |
| U3 | Acquisition of a missing finite PURE capability, separate admission, actual use, local DRS storage and fresh warm readmission |
| U4 | Integration of those mechanisms and their associated execution and evidence obligations |

[Common-runtime implementation checkpoint](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/docs/common_action_and_dynamic_composition_checkpoint_v01.md) describes their mechanisms and named historical evidence. It retains the admission status of its own historical proposal; use the [Radik evidence map](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) for the separate application acceptances. This Wiki does not turn historical planning text into a new acceptance.

## A task can continue when a bounded capability becomes available

One accepted Radik profile reached a calculation for which no admitted capability was available. A controlled deterministic producer supplied a small PURE function. Separate native validation tested all 256 inputs of its finite domain before the function became usable.

For input 37, the function `(3*x+7)%256` returned 118. A later label Work consumed that value and produced `SHELF-07-BIN-06`; the completed baseline was retained. A separate warm task used input 58, obtained fresh admission without generating a new candidate, and consumed 181 to produce its own label.

The interesting event is continuation: a newly admitted output reaches later work in the task. This Stage07 profile used deterministic generation and no LLM calls. It does not establish an unrestricted code-writing agent. Its store and controlled logical time are specific to the recorded invocation.

[Stage07 producer-to-consumer evidence](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/stage07_pure_capability_passage/v01/actual_acceptance_01/independent_checked_facts.json)

## More work inside one Radik; cooperation between independent Radiks

A child Work is part of a runtime structure under its applicable local contracts. A separately operated Radik has its own state, policy and local Root. These are different relationships.

The future multi-participant scenario combines them: a participant may decompose its own task, request permitted information from another participant and decide locally how to use the returned evidence. An external DRS supports discovery and exchange; it does not become a central authority over all participants.

[Authority and data](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) explains that boundary. The [roadmap](https://github.com/AAkhtanin/radiolaria-radik/wiki/roadmap) takes it from the existing local mechanisms to a bounded internet pilot.