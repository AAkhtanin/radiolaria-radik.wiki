---
title: memory-and-time
---
# Continue the work without making the past current again

You return to a task. One document is unchanged; another has a new condition. The earlier answer may still contain useful work, but it cannot decide its own relevance to the new situation.

Radik keeps memory in the application. The model receives a prepared context for its current role. The application retains task history, source relationships and time limits, then checks which material can contribute now.

**Updated 22 November 2026.** This page connects the historical terminal and accepted memory profiles with the later Green and station experiments. Source links at `e8537504` describe the **17 November checkpoint**. The current installer has its own [verification boundary](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview).


## Three different things you can observe

| Observation | What it establishes |
|-------------|---------------------|
| A saved task is reopened, or terminal `history` / `result` displays it | The application can retrieve a historical record. |
| A new result is written to memory and read back | The stored payload matches the accepted material in that write. |
| A new consumer actually uses eligible saved material | Memory contributed to current work. |

These observations answer different questions. The 17 November interactive case shows a new result and checked memory write. Earlier accepted Radik profiles separately show useful warm consumption and continuation after a normal restart. That implementation contains the eligibility and warm path. The later Green exercise adds saved-answer reopening with zero new role requests, while the station's measurement-return experiment shows a new case consuming earlier material. Each observation has its own scope.

[17 November memory implementation](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/memory.py) · [17 November execution and warm path](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_native.py)

## How material earns a place in the next task

In the 17 November adapter, memory selection binds the normalized goal, criterion, task profile, topic and source identities, revisions and hashes. A verification task also binds its candidate answer. This is an exact structured meaning key, not an embedding search for any vaguely similar conversation.

The application checks owner and policy compatibility, source state and temporal fitness. A fresh local Root decision then governs descent to the saved payload. The original decision remains evidence about the past; it does not become a current permission.

For a suitable warm task, the application can avoid issuing new model-role calls and use its checked saved material through that profile's native path. If the match or conditions fail, old material cannot silently stand in for the new task.

[Meaning scope](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/task_spec.py) · [Selection and fresh descent](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/memory.py)

## Time-in-the-Loop: time changes what is usable

A timestamp tells you when something happened. Time-in-the-Loop goes further: temporal conditions participate in whether the material may be used for the present request.

Reading an old result today does not make it newly accepted today. Restarting a process does not renew a source's validity. Verifying an old signature does not extend an action's permission.

The 17 November informational profile preserves original acceptance times and caps validity by the earliest applicable boundary. Its configured ceilings are three hours for informational validity and two hours for reuse, with earlier source or policy limits taking precedence. They are profile settings, not a promise that every record stays usable for those durations.

[Temporal rules in the 17 November adapter](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_temporal.py) · [Reference memory/time law](https://gitlab.com/radiolaria/radiolaria-os/-/blob/800f38c3407b3f4ec93dc943c977ffeecb614881/specs/current_architecture_lock_v01.md)

## One changed source, one changed part of the work

An accepted Stage04 comparison used fictional providers Alder and Birch. Alder changed its response promise from one working day to three; Birch did not change.

Radik recomputed the affected branch. The unchanged native child was not queued again. The exact earlier Birch extract reached the new business-result consumer alongside the new Alder material.

The important event is the new consumer using both products. A “cache hit” label alone would not show that connection. The recorded passage used six model-role calls across its initial and changed-source work; it did not establish zero-model recomputation or a measured speedup.

[Recorded selective update](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/g2e_successor_passage/p30_actual_acceptance/native_consumer_review.json)

## A new process can use old work through a fresh decision

In a separate Stage04 record, a task about fictional store Moss finished and the process closed normally. A new process started with empty controllers and a new operation. It read the saved material, applied current checks and consumed it through a new native memory operation, with no new model call for that reuse.

The original acceptance and expiry times remained unchanged. This is useful continuation after a normal restart. At the 17 November checkpoint, a convenient fresh-session launcher was still a separate product milestone. The 22 November Mac preview now supplies a packaged launcher; that package's smoke check does not itself repeat this historical warm-consumption experiment. Crash and power-loss recovery need their own controls.

[Restart and consumer evidence](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/g2e_successor_passage/p31_actual_acceptance/memory_control_restart_review.json)

## Experience can change which check runs next

In Stage05, a source check found that fictional Service Rowan had left call prices unspecified. The resulting scoped experience was qualified under current conditions. A later task selected a targeted condition audit instead of general source verification, and that native operation actually ran.

The lesson did not become a universal rule for unrelated topics. When Rowan's source changed, the old source binding was refused before dispatch. This is runtime experience affecting work selection, not training the model's weights.

[Experience-to-consumer mapping](https://github.com/AAkhtanin/radiolaria-radik/blob/5ab152aff5417f159b93a2bd6edb70b63fc072d9/review/stage05_qualified_experience_passage/v10_actual_acceptance/consumer_factual_mapping.json)

## Reopening a Green answer is one useful observation

The controlled Green exercise first totals 6 West pieces and 22 East pieces: **28**. Replacing the East source with six boxes makes the branch request a child conversion. With five pieces per box supplied by the packing sheet, the new result is **36**. Removing the packing sheet leaves the conversion unsupported.

Reopening the saved answer issued **zero additional role requests**. This proves retrieval of that recorded answer in the controlled exercise. It does not, by itself, demonstrate a new task consuming the answer through the warm path. The run used eleven controlled role exchanges and native local work. [Green file exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task).

## A new case can find old evidence and still reach a different conclusion

In a later controlled station experiment, W3's request and main reading of **3.200 kg/s** are held fixed. Two separate runs from the same checkpoint supply an independent spot reading of **3.200** or **3.575 kg/s**. The native calculation records **0.000** or **+0.375 kg/s**. The returned result is appended; the original answer remains in the case.

W7 then finds W3's earlier agreement through **LocalDRS**, the station's local record store. W7's own W8 acquisition gives **3.200 kg/s** at the spot and **3.700 kg/s** at the main channel, so its discrepancy is **−0.500 kg/s**. Finding a relevant old record does not make its old conclusion current.

At that same acquisition, W6 is waiting for endpoint **pressure in bar**. The flow reading in **kg/s** leaves that question open. Applicability depends on the case and the quantity being measured, as well as the arrival of new data.

This experiment comprises three controlled cases, nine synthetic role calls and nine native cells, with zero real equipment actions. It is separate from the historical night run and from the current installer's smoke check. [Measurement-return record](https://github.com/AAkhtanin/radiolaria-radik/blob/389d6450995855e472f5913d927601adf2ab3465/exhibitions/liquid-transfer-station/measurement-return.xml) · [Station tour](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station).

## Read the observation time, the answer time and the receipt separately

The recorded pump case W764 returned to baseline after **243 seconds**, while its answer was saved after **441 seconds**. A later measurement request was declined. The earlier recovery cannot be attributed to the later answer.

In the prior-shift W59 case, the training receiver acknowledged a measurement request at **20:27:42.172 UTC**. The record establishes receipt, with the unit still RUNNING and zero equipment actions. It supplies no returned physical measurement or recovery time. These timestamps identify different events; none renews another event's authority or settles its outcome. [Selected historical cases](https://github.com/AAkhtanin/radiolaria-radik/blob/389d6450995855e472f5913d927601adf2ab3465/exhibitions/liquid-transfer-station/historical-cases.json).

## What this means for an interactive Radik

The application can keep an intelligible past while accepting new questions. Green now provides the browser workspace; its released package preserves a draft and selected files across station navigation. The controlled file and measurement-return exercises show specific ways earlier work reaches later inspection or calculation. The roadmap extends these paths, while live work on the exact current installer and another physical Mac remain acceptance checks.

The invariant is simple to state: **retain useful work, preserve what actually happened, and decide its present use afresh**. [Use Radik](https://github.com/AAkhtanin/radiolaria-radik/wiki/use-radik) · [Work and branching](https://github.com/AAkhtanin/radiolaria-radik/wiki/work-and-branching) · [Roadmap](https://github.com/AAkhtanin/radiolaria-radik/wiki/roadmap)