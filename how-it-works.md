---
title: how-it-works
---
# From your task to work the application can accept

You bring a question and selected files to Green, Radik's browser workspace. Radik turns that input into a task with a criterion and source texts. From that point, the application has several responsibilities: give each model role its context, check what comes back, execute admitted native work, decide locally whether to accept the result, and preserve the record.

The model supplies semantic proposals. Radiolaria's runtime supplies the machinery that connects those proposals to work. Radik supplies the interactive application around that machinery.

**Updated 22 November 2026.** Green + Liquid Transfer Station is available as a [Mac preview](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview). The detailed terminal pipeline pinned below at `e8537504` is the **17 November reference checkpoint**. Later Green and station observations have their own evidence; an older route limit or transport setting is not silently promoted to a claim about every later configuration.


## See the work in Green

In Green, **New task** starts with your question, and **Choose files** identifies its intended material. In a ready live session, **Review task and files** lets you inspect the text before **Send**. The separate **Liquid Transfer Station** view presents synthetic observations and the cases that investigate them. **Open Green cockpit** returns to the retained draft.

The current installer was checked through launch, workspace creation, file selection, navigation, synthetic telemetry and shutdown with zero model attempts. Live sign-in, task submission and a complete station investigation on that exact package are the next checks. The [release](https://github.com/AAkhtanin/radiolaria-radik/releases/tag/mac-green-station-preview-20261122) records this boundary.

The earlier controlled [Green file exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) shows what the work can look like: an amended inventory reports boxes, branch B asks child B1 for the packing conversion, and the parent consumes that result to calculate 36 pieces. A source change has a visible consequence in the work structure. The [station tour](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station) follows a different input: changing observations, their quality and their recorded investigation outcomes.

## Follow the 17 November task path

The 17 November terminal reports significant events as they occur. The table below explains that checkpoint's **cold informational task**. After intake, Radik first checks for eligible saved material; a qualifying warm path can avoid the new role-call sequence. An external-effect path adds its own permission boundary.

| Phase | What happens | Why it matters |
|-------|--------------|----------------|
| Your input | The application captures the goal, criterion, profile and selected source bytes. You confirm their transfer to the model. | The task has an explicit input and disclosure boundary. |
| Intake decision | Local Root review checks the bounded intake. | Text supplied by a user is brought into the application's current scope. |
| Memory eligibility | The application checks whether saved material matches the current request and conditions. | A valid warm path can continue from prior work; otherwise fresh work begins. |
| Orchestrator | A model role proposes a route and identifies uncertainty. | Meaning helps select how to approach the task. |
| AVF and route acceptance | Runtime evaluates the finite route candidates, records hard-mask failures, checks the selected route, and obtains a local Root decision. | A suggested route must become an accepted route before it drives the next phase. |
| BSEP | Runtime constructs and validates the bounded semantic evidence packet and its relationship to the accepted route. | A checked consumer projection carries the accepted route, evidence selection and BSEP binding into the next role's context. |
| Architect | A model role proposes the bounded work product, source references, answer text and uncertainty. | A proposal can now be checked and materialized as actual work. |
| Native Work | Runtime admits the native callbacks and executes the selected work structure through its Host. | Checked inputs and predecessor products reach a concrete consumer. |
| Critic | A model role assesses the actual candidate and native work supplied to it. | Review concerns the work that happened, rather than an unrelated answer. |
| Local acceptance | Native validation and a fresh local Root decision determine whether the result is accepted. | Critic advice does not accept itself. |
| Result and memory | The application records the result, reads it back and checks the associated memory write. | The answer has a durable application record after the model calls end. |

[17 November role pipeline](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_roles.py) · [Route and BSEP construction](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_semantics.py) · [Native execution](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_native.py)

## The roles do not need to remember an earlier conversation

Orchestrator, Architect and Critic are responsibilities within the task. They can be served by the same model. Their names do not imply three separately trained models, three independent owners or three installations.

Radik prepares a new request context for each role. In the transport pinned at the 17 November checkpoint, requests carry no `conversation` or `previous_response_id`; the tool list is empty, tool choice is disabled and the request sets `store=false`. Task continuity comes from the application.

The roles still exchange useful work. Architect receives a checked predecessor context; Critic receives the candidate and the actual native work. The runtime mediates these handoffs and verifies their bindings. In that preview, each role context also includes the selected source texts. BSEP is therefore not a claim that the other role sees no source material.

The useful distinction is **explicit application-managed context rather than hidden conversational continuity**. Provider-side retention is a separate question; request fields alone do not establish a zero-retention service.

[Request construction](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/openai_plan_transport.py) · [Role contexts and predecessor checks](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_roles.py)

## AVF: which directions remain viable?

**AVF means Attractor Viability Field.** It evaluates candidate directions under constraints. HardMask records failures of required conditions. In the documented finite evaluator, a masked candidate receives a zero score and remains visible in the ranked report. Soft penalties adjust the scores of unmasked candidates. The report is advisory; Root still decides whether the route is accepted.

In the 17 November Radik adapter, the finite candidates are `short`, `decomposed` and `nested`. The model's proposed route receives 0.9 and the others 0.7. An expired-material candidate starts at 1.0, but its failed TTL condition reduces its score to zero. The adapter checks the expected selection and masking outcome before asking Root to accept the route. The initial preference cannot make the expired material eligible.

These scores belong to that bounded adapter. They are not measurements of a learned universal optimizer. AVF constrains and ranks; it creates neither truth nor action permission.

[17 November AVF use](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_semantics.py#L162) · [Score calculation](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/hedgehog/avf_v02.py#L447) · [Ranked report](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/hedgehog/avf_v02.py#L718) · [Canonical authority boundaries](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/specs/current_architecture_lock_v01.md#L282)

## Game theory: implemented mechanisms and their scope

The 17 November route selector is one small use of AVF. Earlier accepted Radik work also exercises the reference kernel's pressure and budget allocator. In Stage05, qualified experience changes seven checks from four quotation checks and three qualification checks to three and four. Both recorded runs spend the same nine native work units, including setup and the final consumer, which uses all seven selected outputs. A prohibited branch receives no work even with attractive ranking inputs. This is a recorded redistribution of work, not a measured speedup. [Allocator code](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/qualified_strategy.py#L269) · [Accepted allocation observations](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/stage05_qualified_experience_passage/v10_actual_acceptance/full_requirements_matrix.json#L489)

Those nine native work units are distinct from that terminal profile's limit of nine model-role attempts per session and three per task. The allocation exercise made no new model calls. Its earlier accepted evidence is explicitly retained in the final Stage05 acceptance; it was not rerun in the final Rowan/Alder operation. [Preview limits](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/config/stage08_regular.py#L68) · [Stage05 acceptance and limits](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/stage05_qualified_experience_passage/v10_actual_acceptance/stage05_acceptance.json#L35)

The reference kernel additionally implements a finite bargaining criterion. It filters for hard feasibility and each participant's disagreement threshold, removes strictly dominated candidates, then ranks the remaining candidates using an exact Nash-product criterion. A controlled Airline example changes the prepared offer from EUR 790 to EUR 815 when the disclosed preference changes from price to comfort. The recommendation still requires the separate current decisions of Client, Airline and Bank Roots and grants no permission itself. Both outcomes are preparation only, without booking or payment. [Strategy implementation](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/hedgehog/gate4_strategy_reference_v01.py#L32) · [Recorded comparison](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/docs/showcase/gate4_reference_v01/README.md#L21)

This calculation has explicit missing-evidence and no-deal outcomes. It is a finite reference bargaining criterion, not a Nash-equilibrium solver or a proof of strategic truthfulness. The 17 November informational preview does not invoke it for its three routes. [Exact mathematics and scope](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/docs/showcase/gate4_reference_v01/technical_appendix_v01.md#L136)

## BSEP: a structured view of the task and its evidence

**BSEP means Bounded Semantic Evidence Packet.** It is the canonical semantic membrane between an accepted route context and the semantic work that follows.

An accessible way to read it is: **what do we know here, what is missing, what remains uncertain, and within which boundaries may the next role propose work?**

| Packet content | The question it answers |
|----------------|-------------------------|
| Observed semantic facts and source references | What material supports this task context? |
| Missing evidence and uncertainty | What has not been established? |
| Risk boundaries and rejected routes | What must this proposal avoid? |
| Required approvals or conditions | What would still need to be satisfied? |
| Authority boundaries | Which decisions cannot be made by this role? |
| Selected vectors, guards and provenance links | Which accepted route and preceding evidence does this packet belong to? |

The packet is built and validated by runtime. The 17 November code checks its relationship to the route context, Orchestrator proposal and structured rationale, then binds it to the task, transaction and owning local Root.

In that adapter, Architect receives a checked projection of the source family, including its BSEP binding, together with the checked Orchestrator product, task, policy and selected sources. The full BSEP remains part of the native source family. An engineer can inspect both what was established locally and what actually crossed the model boundary.

BSEP is a structured evidence **packet**, with explicit provenance and bounded fields. It organizes what is known, unknown and conditional. It is not a numerical state matrix, executable plan or action grant. Runtime constructs the executable topology later.

In that implementation, the adapter derives some packet statements and boundaries from the checked route and task. Model contributions and runtime-generated bindings remain separately identifiable.

[Inspect the actual packet construction](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_semantics.py).

## Native Work makes the handoff concrete

A model can propose a quotation and its meaning. The application can then check that the quotation belongs to an approved source and matches an exact UTF-8 span. A later Work can consume the checked output of an earlier Work.

For the recorded 17 November comparison, native code checked task and source bindings, extracted the quoted spans and assembled a source-bound business result. It retained the model's proposed recommendation and uncertainty. It did not independently prove every semantic statement or derive the museum recommendation through a separate theorem prover.

The distinction makes the result more useful to inspect: you can separate what the model proposed, what native code established and what local review accepted. [Native work bodies](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_work.py) · [One complete observation](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-walkthrough)

## Root is a local decision boundary

Root is implemented as local runtime decision machinery. It is not a fourth model or a senior chatbot. In the 17 November free-input path, local decisions occur at intake, route acceptance and result acceptance.

Acceptance is specific to the submitted material, current scope and applicable conditions. An external action needs its own scoped permission. The [authority page](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) explains how that permission reaches Host and Effect Firewall without becoming transferable authority.

## Inspect the terminal record as well

The 17 November event stream reports intake, consumed role results, BSEP preparation, native Work start and return, local result acceptance and memory readback. `history`, `result` and `memory` expose application records. `details` can show the actual request and checked role product while the corresponding live controller is available.

Green now provides the browser entry, and the station exhibit provides a timeline of selected recorded observations, role events and outcomes. These views expose application evidence, not a model's private internal reasoning. [17 November terminal implementation](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/local_interactive_preview.py) · [Command guide](https://github.com/AAkhtanin/radiolaria-radik/wiki/use-radik)

## A returned measurement can revise a case without erasing its first answer

In the separate measurement-return experiment, W3 starts from the same request, main reading of 3.200 kg/s and checkpoint. One run supplies an independent reading of 3.200; another supplies 3.575. Native calculation records discrepancies of 0.000 and +0.375 kg/s, respectively. The returned result is appended while the original answer remains available.

A later case, W7, finds W3's old agreement in the local record store. It then uses its own W8 readings and obtains −0.500 kg/s. At the same acquisition, W6 needs endpoint pressure; a flow reading cannot answer that question. These three controlled cases used nine synthetic role calls and nine native cells, with zero real equipment actions. [Measurement-return evidence](https://github.com/AAkhtanin/radiolaria-radik/blob/389d6450995855e472f5913d927601adf2ab3465/exhibitions/liquid-transfer-station/measurement-return.xml) · [Memory and time](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time).

This is a concrete way to read the architecture: the model's contribution, the calculation, the applicable source and the retained history remain distinguishable as the situation changes.