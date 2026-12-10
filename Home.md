# Radik: give it a task, follow the work

**Green 21.3-r05 for Apple Silicon** · [Download for Mac](https://github.com/AAkhtanin/radiolaria-radik/releases/download/online-pizzeria-21.3/Radik_Online_Pizzeria_21.3-r05_Mac_arm64.tar.gz) · [First launch and verification](https://github.com/AAkhtanin/radiolaria-radik/blob/main/docs/public/online-pizzeria-21-3/README.md)

Extract the entire archive into a new folder. Open **Mac_client → Open Green.command** and keep Terminal open.

[Earlier Green + Station preview · 22 November](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview)

**Bring a question and the files it depends on. Follow how Radik turns them into work, an answer and a history you can inspect.** Radik is an interactive application built on the Radiolaria reference kernel. **Green** is its browser workspace. **Liquid Transfer Station** gives that workspace a changing stream of synthetic instrument readings and investigations you can open.

A corrected document can change a calculation. A fresh measurement can change a conclusion. An earlier result can help with a new question while leaving part of it unresolved. Radik keeps the sources, work and decisions behind those changes available for inspection.

**[Download Radik Green for Apple Silicon](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/Radik_Green_Station_Mac_Preview_20261122.tar.gz)** · **[Install and open the preview](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-station-mac-preview)** · **[Explore recorded cases](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station#explore-the-recorded-exhibition)**

Extract the complete archive and open `Radik Green Station/OPEN_RADIK.command`. Python and the required dependencies are included. Green opens first. **Liquid Transfer Station** takes you to the station; **Open Green cockpit** returns to the same draft.

## Start with something you can see

### A document changes. The work follows.

An inventory question starts with six pieces in one record and twenty-two in another: **28 pieces**. A corrected record reports **six boxes** instead. In the recorded Green exercise, the affected branch requests a packing conversion from a child branch and uses the returned value: six pieces plus six boxes of five gives **36 pieces**. Remove the packing source, and the conversion is unsupported.

[Follow the file task and its recorded branch](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task). The example is a controlled experiment with real local computation; its eleven role exchanges are labeled separately from live provider requests.

### A new measurement changes the conclusion.

A station case asks for a measurement. When that measurement returns, Radik can append a new determination and retain the earlier answer. A later case can retrieve the previous result through local memory, then calculate from its own fresh readings. A flow measurement does not close a separate question about pressure.

[See the measurement-return experiment](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station#what-a-returned-measurement-changes). The example lets you inspect both the arithmetic and the reason one case remains open.

### A timeline tells you what actually happened.

In a recorded pump case, the signal recovered before the investigation answer was saved. A later measurement request was declined. Another case contains a training receiver's acknowledgment with zero equipment actions. The timeline preserves these as different events, so a reader can ask what was observed, what was concluded and what was actually acknowledged.

[Inspect the four recorded cases](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station#four-cases-worth-opening). Their station readings are synthetic; the saved investigation records show the work carried out against them.

## What makes the work inspectable?

Model roles propose interpretations, work and assessments. The runtime supplies their context, connects actual outputs to their consumers and records local decisions. Useful history can remain available after a model call ends. Permission still belongs to a particular action under its current conditions.

You can follow the application at the level you need: a saved answer, its sources, a branch and its returned result, or the boundary where a proposal needs permission.

| Your question | Read next |
| --- | --- |
| How do I open the application? | [First launch and verification](https://github.com/AAkhtanin/radiolaria-radik/blob/main/docs/public/online-pizzeria-21-3/README.md) |
| How do I give it my own files? | [Use Radik](https://github.com/AAkhtanin/radiolaria-radik/wiki/use-radik) |
| Where do model roles, AVF and BSEP enter? | [How it works](https://github.com/AAkhtanin/radiolaria-radik/wiki/how-it-works) |
| How does work gain a useful child branch? | [Green file exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) · [Work and branching](https://github.com/AAkhtanin/radiolaria-radik/wiki/work-and-branching) |
| What can earlier work contribute to a new task? | [Memory and time](https://github.com/AAkhtanin/radiolaria-radik/wiki/memory-and-time) |
| Who permits an action, and where can my data go? | [Authority and data](https://github.com/AAkhtanin/radiolaria-radik/wiki/authority-and-data) |
| What was observed in each version? | [Evidence and status](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) |
| Where should my engineer or AI assistant begin? | [Engineer start](https://github.com/AAkhtanin/radiolaria-radik/wiki/engineer-start) |

## Current release and next checks

**Mac preview published · 22 November 2026.** The exact package was checked on Apple Silicon with macOS 26.5.2 and Chrome: launch, workspace creation, two selected files, draft retention across navigation, advancing synthetic readings and orderly shutdown, with **zero model attempts**. Live sign-in, **Send** and a complete station investigation on this package remain the next checks, followed by a second physical Mac. [Version and evidence](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) · [Release](https://github.com/AAkhtanin/radiolaria-radik/releases/tag/mac-green-station-preview-20261122).

The [FAQ](https://github.com/AAkhtanin/radiolaria-radik/wiki/faq) answers installation and terminology questions. The [roadmap](https://github.com/AAkhtanin/radiolaria-radik/wiki/roadmap) sets out the next acceptance checks and the longer path toward independent Radiks exchanging material through an external DRS.

Earlier terminal runs and Stage01–08 remain in the [project history](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status#from-stage01-to-the-interactive-application). They explain how the application was built and keep their own versions and evidence.
