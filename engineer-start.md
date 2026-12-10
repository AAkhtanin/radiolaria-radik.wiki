---
title: engineer-start
---
# Inspect Radik, then prepare your own installation

**Current browser preview · 22 November 2026.** [Download Green + Liquid Transfer Station for Apple Silicon](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/Radik_Green_Station_Mac_Preview_20261122.tar.gz), extract the complete archive and open `Radik Green Station/OPEN_RADIK.command`. This preview includes CPython 3.14.5 and its dependency wheels. Follow the [Mac installation guide](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview) for the workspace, account and first-task steps.

Start with a question you can follow all the way through the application. In Green, ask how a conclusion changes when one input file changes. In Liquid Transfer Station, ask which observation became a case, which work was admitted, and what the saved outcome actually establishes. The [Green file exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) and [station guide](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station) give these two reading routes through the same application.

For an AI-assisted inspection, begin with [READ_RADIK.xml — the project reading map](https://github.com/AAkhtanin/radiolaria-radik/raw/main/docs/public/READ_RADIK.xml). Follow its links into the instructions, architecture, source code and evidence. The separate [release curator XML](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml) describes the Green + Station package and its recorded checks. The source paths below are pinned to the published preview so the material you inspect stays identifiable.


## Start with the right tree

| Purpose | Exact public object |
|---------|---------------------|
| Install the current Apple Silicon application | [Green 21.3-r05](https://github.com/AAkhtanin/radiolaria-radik/releases/download/online-pizzeria-21.3/Radik_Online_Pizzeria_21.3-r05_Mac_arm64.tar.gz) · [First launch and verification](https://github.com/AAkhtanin/radiolaria-radik/blob/main/docs/public/online-pizzeria-21-3/README.md) |
| Inspect the Green 21.3 source delta and its pinned build inputs | [Source notes](https://github.com/AAkhtanin/radiolaria-radik/blob/3f3b8ba9d322313d555171f071d7787d49132c90/source/online-pizzeria-21-3/README.md) |
| Inspect the 22 November browser preview source | [`8622a8b`](https://github.com/AAkhtanin/radiolaria-radik/tree/8622a8b0cd17d65a7615db559a37fa9a557577e1) — tag `mac-green-station-preview-20261122`, branch `preview/mac-green-station-20261122` |
| Read the 22 November publication and evidence scope | [Release curator XML](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml) and [source installation guide](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/README.md) |
| Explore the separate recorded exhibition | [`389d645`](https://github.com/AAkhtanin/radiolaria-radik/tree/389d6450995855e472f5913d927601adf2ab3465/exhibitions/liquid-transfer-station); [download its ZIP](https://github.com/AAkhtanin/radiolaria-radik/archive/389d6450995855e472f5913d927601adf2ab3465.zip), extract and open `exhibitions/liquid-transfer-station/index.html` |
| Read the project landing page and maintained public documents | [`main`](https://github.com/AAkhtanin/radiolaria-radik/tree/main) is the documentation surface; the application source is in the pinned preview tree above |
| Historical Mac Pilot source, 18 November | [`772c61f7`](https://github.com/AAkhtanin/radiolaria-radik/tree/772c61f72d2fe0d1c6f1df4ab149e32d8f2a8793) — use the [release asset](https://github.com/AAkhtanin/radiolaria-radik/releases/tag/mac-pilot-20261118) for installation |
| 17 November implementation and preview | [`e8537504264f5ea8fa5d38d5895e6cad533c64cd`](https://github.com/AAkhtanin/radiolaria-radik/tree/e8537504264f5ea8fa5d38d5895e6cad533c64cd) |
| Historical landing-page baseline | [`f09cc384f54632160e31d0a1f78e2a40c875c850`](https://github.com/AAkhtanin/radiolaria-radik/tree/f09cc384f54632160e31d0a1f78e2a40c875c850) |
| Radiolaria reference used by the 17 November preview | [`800f38c3407b3f4ec93dc943c977ffeecb614881`](https://github.com/AAkhtanin/hedgehog-os/tree/800f38c3407b3f4ec93dc943c977ffeecb614881) |

For installation, choose the named release asset. Use the checksummed installer for the runtime. Source clones and automatically generated source archives are for inspecting the code; the source notes show how to reconstruct the applicable version.

The 17 and 18 November rows identify earlier terminal releases. For historical inspection, the **17 November preview** [publication map](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/PUBLICATION_UPDATE_LOCAL_PREVIEW_01.json) identifies the published bodies and omissions. The source-only export contains 271 origin entries mapped to 242 distinct bodies. It does not include the owner's private state, credentials or a transferable runtime admission.

## Find the mechanism behind your question

| Your question | Start with |
|---------------|------------|
| Who counts as a participant, a model role or a unit of work? What is actually handed to the next role? | [Roles, explicit context and BSEP](https://github.com/AAkhtanin/radiolaria-radik/wiki/how-it-works), then [FAQ](https://github.com/AAkhtanin/radiolaria-radik/wiki/faq) |
| What prevents a proposal, module or receipt from becoming permission to act? | [Local Root, Host and Effect Firewall](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) |
| Does a valid signature or a successful check make the whole result usable? | [Integrity, present applicability and local permission](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) |
| What remains useful after a source changes or a process ends? | [Memory eligibility and Time-in-the-Loop](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time) |
| When does review stop, and what survives a later failure? | [Dependencies, bounded review and retained work](https://github.com/AAkhtanin/radiolaria-radik/wiki/work-and-branching), then [FAQ](https://github.com/AAkhtanin/radiolaria-radik/wiki/faq) |
| What does replay prove? Can an unknown outcome be treated as a failed attempt? | [FAQ](https://github.com/AAkhtanin/radiolaria-radik/wiki/faq) and [evidence boundaries](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) |
| How do independent owners cooperate without sharing permission? | [MultiRoot and the local peer record](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) |
| Where does game theory affect actual selection or work? | [AVF, bounded allocation and the reference bargaining criterion](https://github.com/AAkhtanin/radiolaria-radik/wiki/how-it-works) |
| What was built before the current preview, and where is it recorded? | [Stage01 through Stage08, FULL03 and interactive preview](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status#from-stage01-to-the-interactive-application) |

For current browser work, use the source route below together with the [release curator XML](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml). The [project reading map](https://github.com/AAkhtanin/radiolaria-radik/raw/main/docs/public/READ_RADIK.xml) connects the documentation, source and evidence routes. The earlier [engineering handoff](https://github.com/AAkhtanin/radiolaria-radik/blob/main/docs/public/ENGINEER_HANDOFF.md) remains useful for the terminal and Stage08 history. Keep each document’s source version attached to its claims.

## Read along the task's path

### Current Green and Station route — 22 November 2026

Every source link in this table uses the published preview commit `8622a8b0cd17d65a7615db559a37fa9a557577e1`.

| Read | Source | Question to answer |
|------|--------|--------------------|
| Start the local browser application | [OPEN_RADIK.command](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/OPEN_RADIK.command) | How does the packaged entry start the local service? Read its [installation guide](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/README.md) alongside it. |
| Connect the browser to application events | [pilot_browser.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/pilot_browser.py) | How does the loopback interface connect input and recorded events? The browser surface starts in [index.html](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/support/browser/index.html). |
| Follow a Green file case | [green_file_case.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/green_file_case.py) | How do file proposals, native Work, verified history and an explicit selective revision form one case? |
| Inspect the exact file contribution | [green_file_material.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/green_file_material.py) | Which inventory records are offered to the semantic roles? |
| Locate admitted calculation | [green_file_work.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/green_file_work.py) | How does the native D slot use a PURE Host under each cell’s Root? |
| Read a station proposal | [bsep_station.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/bsep_station.py) | Which observation remains in the receipt, and which bound selections enter Work? |
| Trace station input into Work | [pilot_station.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/pilot_station.py) | Where does owned input enter ordinary registered Work, and where is its consumption observed? |
| Follow a live-shift case | [station_shift_case.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/station_shift_case.py) | Where are role input, local admission, scoped Work, Critic and the historical joins connected? |
| Inspect the shift allowance | [station_shift_grant.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/station_shift_grant.py) | What allowance belongs to this shift? Page viewing, account sign-in and shift permission are separate steps. |
| Inspect retained station measurements | [station_shift_memory.py](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/app/station_shift_memory.py) | Which completed synthetic measurements become bounded LocalDRS records? |
| Read what the station displays | [station_overview.js](https://github.com/AAkhtanin/radiolaria-radik/blob/8622a8b0cd17d65a7615db559a37fa9a557577e1/pilot/mac/support/browser/station_overview.js) | Follow the overview, then its neighbouring station_desk.js, station_plant.js and station_capture.js views. |

For a guided file investigation, follow [one changed source through Green](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task). For the station, follow [observations, work and saved outcomes](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station). The recorded exhibition opens from its own ZIP; opening an HTML source file on GitLab does not run the exhibit.

### Historical terminal route — 17 November 2026

The following source links retain the **17 November preview** baseline `e8537504…`. They explain the earlier terminal observations and remain useful for reproducing their reasoning. Current browser source lives under `pilot/mac/` in the preview tree above.

| Read | Question to answer |
|------|--------------------|
| [Preview guide](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/docs/local_interactive_preview.md) | What could a user do in that terminal preview, and what was observed with the real provider? |
| [local_interactive_preview.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/local_interactive_preview.py) | How do a typed goal, selected files and explicit confirmation become a task? |
| [task_spec.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/task_spec.py) | Which profiles, limits and meaning bindings define the task? |
| [dynamic_roles.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_roles.py) | Which request does each role receive, and how is its actual response consumed? |
| [dynamic_semantics.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_semantics.py) | How do AVF, route Root and BSEP connect the first proposal to later work? |
| [dynamic_native.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_native.py) and [dynamic_work.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_work.py) | Which actual native inputs and outputs reach a consumer? Where does local acceptance occur? |
| [memory.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/memory.py) and [dynamic_temporal.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_temporal.py) | What can be retained, and when can it be used again? |
| [task_store.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/task_store.py) and the preview command loop | How are tasks, selected results and history preserved? |
| [stage08_entry.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/stage08_entry.py) and [normal_session.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/normal_session.py) | How is the operation opened, checked and closed around the user session? |

For the provider boundary, add [prepared_dispatch.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/prepared_dispatch.py) and [openai_plan_transport.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/openai_plan_transport.py). For the common authority rules, read the [reference architecture contract](https://github.com/AAkhtanin/hedgehog-os/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/specs/current_architecture_lock_v01.md).

## What another installation needs

Use the [named installer asset](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/Radik_Green_Station_Mac_Preview_20261122.tar.gz), keep the extracted directory together, and open `Radik Green Station/OPEN_RADIK.command`. The bundled Apple Silicon runtime supplies CPython 3.14.5 for this preview. The old pilot’s separate Homebrew requirement and `START_HERE_RU.txt` belong to that earlier release.

Create your workspace under the displayed finite policy. For provider-backed work, establish your own account access and start a live session. Review the selected files before sending a Green task; for an unattended station shift, separately review and authorize its role-attempt allowance. Being signed in does not itself authorize every operation. The [Mac guide](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview) describes the controls, including **Stop shift**, **End live session** and **Quit cockpit**.

The packaging check observed Apple Silicon, macOS 26.5.2 (25F84), Chrome 157.0.8103.80, workspace creation, selection of two local files, preserved draft on the Green–Station round trip, synthetic readings and normal closure with zero model attempts. Live account sign-in, Send through the provider and a connected station investigation on this build remain separate checks. **A second physical Mac also remains to be checked.** See the [release curator XML](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml) for this boundary and the [roadmap](https://github.com/AAkhtanin/radiolaria-radik/wiki/roadmap) for the next checkpoints.

If you are reviewing or adapting the source, use the pinned preview tree with an independent state layout, allowed material directories and your own current bounded permissions. Historical owner admissions, private state and saved permission records are not transferable installation material.

## Read evidence without confusing versions

The [Stage08 dossier](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/stage08_full_minimal_stand_passage/v01/actual_acceptance_01/README.md) records composite acceptance of nine finite criteria. The [published Stage08 XML reader](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/review/stage08_full_minimal_stand_passage/v01/READ_RADIK_STAGE08.xml) provides an existing reading route.

The historical [stage08_session.py](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/stage08_session.py) also contains the finite stand's scenario command dispatcher. Read it for that evidence; the **17 November** free-input terminal loop is in `local_interactive_preview.py`. The **22 November** browser entry is mapped above.

The 22 November packaging check, recorded Green and station experiments, earlier interactive observations, memory and peer profiles, and FULL03 timing pair have different scopes. Follow the [evidence map](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) before combining claims. Saved authority evidence supports historical inspection; it does not recreate a live issued request or grant permission in your installation.

## A productive review question

Choose one claim and trace its consumer. If a source is reused, which current Work consumed the exact retained material? If a model proposed a route, where did local review accept it? If a write occurred, which current permission reached the bounded effect executor?

That reading style connects the application people can use to the runtime mechanisms engineers can inspect.