# Liquid Transfer Station: follow a case as the evidence changes

**An instrument reading changes. What should be investigated, what can be concluded, and what still needs a measurement?** Liquid Transfer Station makes these questions visible in Radik. It supplies synthetic plant observations, a case timeline and the work returned by model roles and local calculations.

You can open the station inside the [Mac preview](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview), or explore the recorded exhibition without an account. The preview's live investigation controls and the saved exhibition are two different routes.


## Open the station in Radik

In Green, choose **Liquid Transfer Station**. Readings can update before any model shift is authorized. To allow model investigation work, first establish a live session, review the allowed role-attempt budget and choose **Authorize and start shift**. The [installation guide](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview) gives the complete sequence.

An observation carries readings, units, time, quality and origin. A case selects a fixed observation window for its question. Model roles contribute proposals and assessments; admitted local work produces the values and evidence used by the case. A case record can contain an accepted answer, a refusal or a record of where the work stopped.

## Explore the recorded exhibition

1. [Download the recorded exhibition source archive](https://github.com/AAkhtanin/radiolaria-radik/archive/389d6450995855e472f5913d927601adf2ab3465.zip).
2. Extract the archive.
3. Open its `exhibitions/liquid-transfer-station` folder.
4. Open `index.html` in your browser.

The exhibition works from local files without Python, account sign-in or new model requests. It contains an incident replay and a separate measurement-return experiment. [View the source files](https://github.com/AAkhtanin/radiolaria-radik/tree/389d6450995855e472f5913d927601adf2ab3465/exhibitions/liquid-transfer-station). GitHub's source-file view displays HTML source; the steps above open the actual exhibition.

The public projection contains **four recorded cases and 182 selected observation windows**: 152 windows from three night cases and 30 from the earlier W59 case. It is an inspectable selection, with its own verifier and data files.

## Four cases worth opening

| Recorded case | The useful question | What the record establishes |
| --- | --- | --- |
| **W764 — pump condition** | Do correlated vibration, power and temperature changes identify the cause? | The record preserves the observations and a limited conclusion. The signal recovered after 243 seconds; the answer was saved after 441 seconds. A later measurement request was declined. |
| **W2679 — stale pressure** | Is the endpoint pressure fresh enough to answer this case? | A stale 3.18 bar value needs a new reading at that endpoint and an independent reference. A reading at another point cannot silently replace it. The recommendation has no dispatch receipt in this record. |
| **W59 — training request** | Did a request reach its intended receiver? | A training receiver acknowledged the request. Equipment remained RUNNING and equipment actions were zero. No returned physical measurement or recovery is established by that ACK. |
| **W440 — flow balance** | What does a falling inventory mean when the main flows agree? | Both main flows report 3.2 kg/s while inventory falls from 360 to 355.2 kg over the observed interval and a spot reading is stale. The discrepancy warrants investigation; it does not establish a leak by itself. |

The case identifier matters. A receiver ACK in W59 cannot supply the missing dispatch receipt for W2679. A signal's recovery time cannot be used as the completion time of the investigation.

## What a returned measurement changes

The separate controlled measurement-return experiment starts from the same W3 request and checkpoint. It compares two alternative returns:

| W3 alternative | Main flow | Returned independent flow | Difference: independent − main |
| --- | ---: | ---: | ---: |
| Agreement | 3.200 kg/s | 3.200 kg/s | 0.000 kg/s |
| Disagreement | 3.200 kg/s | 3.575 kg/s | +0.375 kg/s |

These are two separate controlled runs from the same checkpoint. Each returned reading appends a determination while retaining the original accepted answer.

Then W7 retrieves the earlier W3 agreement through **LocalDRS**, the local discovery and retrieval path for retained material. W7's own fresh return has an independent reading of 3.200 kg/s and a main reading of 3.700 kg/s. Its current difference is **−0.500 kg/s**. The old agreement is useful history; the new calculation uses the new evidence.

At the same later observation, W6 asks a pressure question in bar. The returned flow measurement in kg/s leaves that question open. This makes the applicability boundary concrete: a measurement must answer the case it is being used for.

The three-case experiment used **nine synthetic role calls, nine native cells, zero real provider requests and zero equipment actions**. Its HTML, XML and verifier are in the exhibition folder.

## Read the events separately

| Event | What it tells you |
| --- | --- |
| Observation | What the synthetic instruments reported, with time and quality |
| Model-role return | What that role proposed or assessed |
| Local work return | What an admitted calculation produced |
| Saved case outcome | What the application accepted or recorded as unresolved |
| Receiver acknowledgment | What the receiver acknowledged receiving |
| Returned measurement | The new evidence supplied for the requested check |
| Signal recovery | When the observed signal returned to its recorded condition |

In the pump case, recovery precedes the saved answer. The record therefore does not attribute recovery to that answer. The training receiver receipt is equally specific: receipt of a request does not demonstrate an equipment action.

## The wider run, including work that stopped

The supplied night inventory contains **3,206 observation rows, 15 incidents, 14 task records, six saved results, eight failed tasks and one unclaimed request**, across two operations. It separately records 36 role attempts: 31 completed, one failed and four with uncertain delivery. A completed role attempt is not the same as a saved case answer.

The public exhibition exposes selected cases. The [curator XML](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml) preserves the wider inventory summary and identifies the private source record; the full private journal is not included in the exhibition. [Evidence and status](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) explains how these records relate.

## What comes next

The current Mac package's checked path covers the interface, navigation, draft retention and synthetic telemetry. Live sign-in, submission and a complete connected investigation on that package are the next acceptance checks. Physical instruments and independently operated nodes require their own implementation and evidence.

[Use Radik with your own files](https://github.com/AAkhtanin/radiolaria-radik/wiki/use-radik) · [Authority and data](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) · [Memory and time](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time) · [Roadmap](https://github.com/AAkhtanin/radiolaria-radik/wiki/roadmap)