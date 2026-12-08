# A changed file turns 28 pieces into 36

**The arithmetic is simple. The useful part is seeing where the new answer comes from.** Two inventory records initially total 28 pieces. An amended record reports boxes, so the work needs a conversion before it can produce a supported total.

This page explains a recorded **controlled Green experiment** and includes its input records. The experiment contains eleven controlled role exchanges, real local Work and browser observations. It is separate from the released Mac installer's zero-attempt launch check and from a new live-provider run.


## Bring the question and the sources

Use this question:

> Compare the inventory records. How many usable pieces do they account for together?

Include this requirement:

> Show the contributions in pieces and identify any unsupported conversion.

The example uses four small text files. Their complete contents appear at the end of this page.

| File | Content that matters |
| --- | --- |
| `west.txt` | 6 usable pieces |
| `east.txt` | 22 usable pieces |
| `carton.txt` | 5 pieces per box, for the same item |
| `amendment/east.txt` | The replacement East record: 6 usable boxes |

These inventory records are a separate example from the airline files supplied with the Mac installer.

## First question: 28 pieces

Attach `west.txt`, `east.txt` and `carton.txt` to a Green task. Review the material before sending it. Both inventory contributions are already in pieces:

```text
West:   6 pieces
East:  22 pieces
Total: 28 pieces
```

The packing record is available, but this version of the question does not need a box conversion.

## Change the source: 36 pieces

For the revised question, use `amendment/east.txt` **instead of** the original `east.txt`; keep West and the packing record.

In the recorded run, the East branch B requested child B1 to obtain the conversion. B consumed the returned value, and the parent used B's contribution:

```mermaid
flowchart TD
    E["East: 6 boxes"] --> B["East branch B"]
    C["Packing: 5 pieces per box"] --> K["Child B1: conversion"]
    K --> B
    B --> T["Parent total: 36 pieces"]
    W["West: 6 pieces"] --> T
```

```text
East: 6 boxes × 5 pieces per box = 30 pieces
Total: 6 pieces + 30 pieces = 36 pieces
```

The saved record shows an actual child contribution reaching its consumer. A future model run can propose a different supported route; the diagram describes this recorded experiment.

## Remove the fact the conversion needs

Repeat the amended question without `carton.txt`. The selected material no longer establishes how many pieces a box contains.

In the controlled check, the conversion remained unsupported. This is a useful outcome: the record identifies the missing evidence instead of silently supplying a packing assumption.

Opening the earlier saved result made zero additional role requests in the recorded exercise. That observation establishes retrieval of the saved result; it does not by itself establish a new task solved through warm-memory reuse.

## What to inspect

Look for four things:

1. The exact source revision used by the task.
2. The units carried by each quantity.
3. The conversion returned by the child branch.
4. The parent's use of that returned value.

Keep the earlier answer alongside the revised result. These are more useful review points than expecting identical wording from a model.

A new live run uses the session and allowance displayed by your installation. Its outcome is a new observation, distinct from the controlled record described here.

## Complete input records

To try the example, save each block as a UTF-8 plain-text file with the indicated name. Keep the original East record and its replacement separate.

### west.txt

```json
{"type": "stock", "item": "seal e3576c", "usable": 6, "unit": "piece"}
```

### east.txt

```json
{"type": "stock", "item": "seal e3576c", "usable": 22, "unit": "piece"}
```

### carton.txt

```json
{"type": "packing", "item": "seal e3576c", "unit": "box", "pieces_per_unit": 5}
```

### amendment/east.txt

Create an `amendment` folder and save this replacement record inside it as `east.txt`:

```json
{"type": "stock", "item": "seal e3576c", "usable": 6, "unit": "box"}
```

For the first question, select the original East record. For the revised question, select its replacement. Do not attach both as if they were two independent stock contributions.

## Follow the mechanism further

[Curator evidence map](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml) · [Work and branching](https://github.com/AAkhtanin/radiolaria-radik/wiki/work-and-branching) · [Memory and time](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time) · [Open Green](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview) · [Liquid Transfer Station](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station)