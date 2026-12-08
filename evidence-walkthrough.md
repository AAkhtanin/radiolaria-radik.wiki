---
title: evidence-walkthrough
---
# One question, entered at the terminal

This is one recorded use of the interactive Radik application on **17 November 2026**. The user typed a question and selected two small text files. No museum-specific command was needed: the ordinary task intake passed the new request through the existing informational runtime.

The subject makes the record easy to read. The observation that matters is the complete path from a person's own input to accepted work, a saved result, a memory write and normal closure.


## What the user brought

The original question was entered in Russian:

```text
Сравни условия посещения двух музеев. Какой вариант подходит для вечернего визита в четверг? Отдельно укажи, каких сведений не хватает.
```

In English: compare the visiting conditions of two museums, identify an option for Thursday evening, and state which information is missing.

The two fictional source files contained these exact texts:

**museum_a.txt**

```text
Museum A membership costs 20 credits.
Entry is available on weekdays.
Evening entry is not specified.
```

**museum_b.txt**

```text
Museum B membership costs 18 credits.
Evening entry is available on Thursday.
Guest access requires a separate ticket.
```

The files total 221 bytes. Radik displayed the material before the user confirmed sending it to the model. This was document-based work; no web search or ticket purchase took place.

## Follow what actually happened

1. **The application captured the task and current source snapshots.** Code formed the task identity and technical bindings.
2. **Orchestrator proposed the route.** Its checked product entered the AVF and local route-decision path. Runtime prepared the BSEP before Architect.
3. **Architect proposed a bounded program and an answer.** It selected the `short` path, supplied the recommendation, uncertainty and two quotations.
4. **Native Work consumed the proposal under current checks.** It verified identities and exact UTF-8 spans, extracted the selected source material and assembled the source-bound product. In this tiny input, the quotations were the complete two files.
5. **Critic assessed the candidate and actual Work.** The local runtime then made its own final Root decision: `ACCEPT`.
6. **The result and memory were recorded and checked.** Result readback matched the accepted artifact. The new memory payload was checked against the accepted result.
7. **The user inspected history and entered `exit`.** The session closed normally; recorded closure covered the child process, process group, reservation and lock.

There were **three real model-role calls**, with no additional provider calls in native Work. The recorded answer retained the model's recommendation; native span checks did not independently derive the recommendation or prove the membership arithmetic. That distinction is visible in the code and the work product.

[Current preview record](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/docs/local_interactive_preview.md) · [Actual native body](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_work.py) · [How the general path works](https://github.com/AAkhtanin/radiolaria-radik/wiki/how-it-works)

## What appeared in the terminal

These are selected authentic lines from different places in the preserved Terminal, not one continuous excerpt:

```text
Задание подтверждено. Проверяю выбранные материалы и память.
│ Локальный Root принял результат.
│ Запись в локальную память подтверждена перечитыванием.
│ Ролевых попыток в этом сеансе: 3 из 9. E и SAVE недоступны.
```

They show submission, local acceptance and checked memory writeback. The current terminal also reports consumed role products, BSEP preparation and native Work start/return. [The event implementation](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/local_interactive_preview.py).

## What the answer said

The accepted Russian answer selected B because Thursday evening was explicit. It distinguished membership at 18 credits from the separate guest ticket, and compared that membership price with A's 20 credits. It treated A's missing evening information as unconfirmed, rather than as a prohibition. It asked for exact opening hours, B's guest-ticket price and A's guest conditions.

Those distinctions are the useful semantic outcome. Source hashes and exact quotations establish the link to the provided documents; they do not prove that the fictional documents describe the outside world.

## What this run adds to the project

It demonstrates a working interactive passage through Radik: **new typed task → selected material → model-role proposals → native Work → local acceptance → result and memory → normal exit**.

It shows a new memory write. Useful warm reuse and source-change behavior have their own [separate evidence](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time). Its native path performed no E or effect SAVE; TaskStore persistence is a different mechanism. The full private Terminal remains in curator custody, while the public preview summarizes the result.

The task took **314.921 seconds** from confirmation to displayed result; normal closure took **4.997 seconds** from `exit`. These are observations from one session. [The evidence map](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) provides the remaining timing boundaries and acceptance details.

To bring a different question, start with [Use Radik](https://github.com/AAkhtanin/radiolaria-radik/wiki/use-radik). The question and source material are yours; the installation's current capabilities define the operations available to process them.# One question, entered at the terminal

**Historical run · 17 November 2026.** This page preserves the first recorded free-input terminal task and its original source links. The current browser entry is [Radik Green](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview). For newer examples, see the [Green file task](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) and [Liquid Transfer Station](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station).

This is one recorded use of the interactive Radik application on **17 November 2026**. The user typed a question and selected two small text files. No museum-specific command was needed: the ordinary task intake passed the new request through the existing informational runtime.

The subject makes the record easy to read. The observation that matters is the complete path from a person's own input to accepted work, a saved result, a memory write and normal closure.


## What the user brought

The original question was entered in Russian:

```text
Сравни условия посещения двух музеев. Какой вариант подходит для вечернего визита в четверг? Отдельно укажи, каких сведений не хватает.
```

In English: compare the visiting conditions of two museums, identify an option for Thursday evening, and state which information is missing.

The two fictional source files contained these exact texts:

**museum_a.txt**

```text
Museum A membership costs 20 credits.
Entry is available on weekdays.
Evening entry is not specified.
```

**museum_b.txt**

```text
Museum B membership costs 18 credits.
Evening entry is available on Thursday.
Guest access requires a separate ticket.
```

The files total 221 bytes. Radik displayed the material before the user confirmed sending it to the model. This was document-based work; no web search or ticket purchase took place.

## Follow what actually happened

1. **The application captured the task and current source snapshots.** Code formed the task identity and technical bindings.
2. **Orchestrator proposed the route.** Its checked product entered the AVF and local route-decision path. Runtime prepared the BSEP before Architect.
3. **Architect proposed a bounded program and an answer.** The accepted route was `short`; Architect supplied the recommendation, uncertainty and two quotations.
4. **Native Work consumed the proposal under current checks.** It verified identities and exact UTF-8 spans, extracted the selected source material and assembled the source-bound product. In this tiny input, the quotations were the complete two files.
5. **Critic assessed the candidate and actual Work.** The local runtime then made its own final Root decision: `ACCEPT`.
6. **The result and memory were recorded and checked.** Result readback matched the accepted artifact. The new memory payload was checked against the accepted result.
7. **The user inspected history and entered `exit`.** The session closed normally; recorded closure covered the child process, process group, reservation and lock.

There were **three real model-role calls**, with no additional provider calls in native Work. The recorded answer retained the model's recommendation; native span checks did not independently derive the recommendation or prove the membership arithmetic. That distinction is visible in the code and the work product.

[17 November preview record](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/docs/local_interactive_preview.md) · [Actual native body](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/dynamic_work.py) · [How the general path works](https://github.com/AAkhtanin/radiolaria-radik/wiki/how-it-works)

## What appeared in the terminal

These are selected authentic lines from different places in the preserved Terminal, not one continuous excerpt:

```text
Задание подтверждено. Проверяю выбранные материалы и память.
│ Локальный Root принял результат.
│ Запись в локальную память подтверждена перечитыванием.
│ Ролевых попыток в этом сеансе: 3 из 9. E и SAVE недоступны.
```

They show submission, local acceptance and checked memory writeback. The terminal at that checkpoint also reports consumed role products, BSEP preparation and native Work start/return. [The event implementation](https://github.com/AAkhtanin/radiolaria-radik/blob/e8537504264f5ea8fa5d38d5895e6cad533c64cd/app/local_interactive_preview.py).

## What the answer said

The accepted Russian answer selected B because Thursday evening was explicit. It distinguished membership at 18 credits from the separate guest ticket, and compared that membership price with A's 20 credits. It treated A's missing evening information as unconfirmed, rather than as a prohibition. It asked for exact opening hours, B's guest-ticket price and A's guest conditions.

Those distinctions are the useful semantic outcome. Source hashes and exact quotations establish the link to the provided documents; they do not prove that the fictional documents describe the outside world.

## What this run adds to the project

It demonstrates a working interactive passage through Radik: **new typed task → selected material → model-role proposals → native Work → local acceptance → result and memory → normal exit**.

It shows a new memory write. Useful warm reuse and source-change behavior have their own [separate evidence](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time). Its native path performed no E or effect SAVE; TaskStore persistence is a different mechanism. The full private Terminal remains in curator custody, while the public preview summarizes the result.

The task took **314.921 seconds** from confirmation to displayed result; normal closure took **4.997 seconds** from `exit`. These are observations from one session. [The evidence map](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) provides the remaining timing boundaries and acceptance details.

To bring a different question, start with [Use Radik](https://github.com/AAkhtanin/radiolaria-radik/wiki/use-radik). The question and source material are yours; the installation's current capabilities define the operations available to process them.