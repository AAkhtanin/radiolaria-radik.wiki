---
title: roadmap
---
# Where Radik goes next

## Product roadmap · 3 December 2026

[Download Green 21.3 for Apple Silicon](https://github.com/AAkhtanin/radiolaria-radik/releases/download/online-pizzeria-21.3/Radik_Online_Pizzeria_21.3-r05_Mac_arm64.tar.gz) · [Release and first-launch guide](https://github.com/AAkhtanin/radiolaria-radik/blob/3f3b8ba9d322313d555171f071d7787d49132c90/docs/public/online-pizzeria-21-3/README.md)

**Green 21.2 field purchase.** Three people used three physical Macs to buy one mushroom pizza and three lemonades for 21.75 GAME EUR. The bank reported one debit. The signed settlement allocated 21.31 to the seller and 0.44 to the bank. The kitchen signed its own ticket. The public package lets a reviewer check 11 signatures and compare the customer's copies of the order, bank statement and kitchen ticket. [Field evidence and offline verifier](https://github.com/AAkhtanin/radiolaria-radik/blob/e5de896206c72b68a985009ad43a6b15c438df20/docs/public/evidence/green-21-2-field-drs/README.md)

**Green 21.3 release rehearsal.** Three independent installations on one physical Mac completed nine live role calls. The customer bought a mushroom pizza and two lemonades for 19.25 GAME EUR. The bank recovered the original payment outcome after a lost reply. All three installations reopened the same order after restart, with one debit and one kitchen ticket. The exported OpenTelemetry trace had 18 spans. The client timed the directory exchange. A server-side DRS span remains unverified. [Rehearsal report](https://github.com/AAkhtanin/radiolaria-radik/blob/3f3b8ba9d322313d555171f071d7787d49132c90/docs/public/online-pizzeria-21-3/REPORT.xml)

### Next application checkpoint · everyday work in Green

The first priority is a reliable conversation from Green Home, with or without files. Domain entries open workspaces for specific responsibilities. A request such as “I’d like pizza” begins a customer conversation from Home. Green looks for a running pizzeria that has chosen to advertise its menu through DRS. It fetches the menu from the seller, verifies the signer, revision and current terms, and shows the offer. The customer can finish there or decide to place an order.

The owner's working session spans these conversations. The owner connects their model account and chooses the scope of a standing permission for that installation. They can then send a request, add a second instruction in the same case, pause and return. Green should handle routine session setup, budget accounting, review and history on their behalf. The number of model calls and child tasks follows the work within the owner's allowance. The owner can inspect usage and stop work. An actual provider sign-in, a request outside the grant or a purchase requiring a decision must be visible to the person who can authorize it.

**First acceptance check.** Start from a fresh home workspace with an ordinary question and no seller contact saved. A different owner starts a pizzeria and opts to advertise a readable menu. That owner returns to Green Home or opens Oil Station. While they are there, send a new request from the first workspace. It should discover the merchant and read its verified menu without asking the person to pick a Customer seat, enter a room code or type an address. Inspect the discovery and the fresh seller response. Reading a menu uses its advertised permission. Moving between screens keeps the service running while Green is open. Explicitly stopping it must prevent a fresh read from being reported as successful.

**Complete purchase and recovery.** Use separate installations on one Mac and the ordinary Green interface. Continue the same conversation to an order when the customer chooses to buy. Establish the required customer, seller and bank permissions for that transaction. Have an owner ask a live question and give a follow-up without repeating technical setup, and let the customer type and pause before confirming. Follow the same order through an authorized purchase, one bank debit and one kitchen ticket. Recover the original bank outcome after a lost reply. Reopen the same case and order after restart. Check that the live calls, owner decisions, signed outcomes and saved purchase trace agree. Count the manual prompts and record why each was needed. A different owner must be unable to use the first owner's grant. This is a target for the next build. The [published walkthrough](https://github.com/AAkhtanin/radiolaria-radik/blob/d45533dfb1a15542032ce5201af0b181abcce328/docs/public/evidence/green-field-and-live/README.md) shows what the earlier releases exercised.

### Then · kitchen stock and the first independently installed domain

1. Accept a delivery into kitchen stock and try two orders against the last available portion. Only one can reserve it. Check that the original balance and outcome can be traced after restart and that replaying a delivery leaves the stock count correct.
2. Package the domain contract, authoring guide, exams and local owner admission. A supplier can sign a delivery document and the kitchen can apply it once. The public station and workshop example already shows how an owner requests and verifies another owner's document. [Station and workshop example](https://github.com/AAkhtanin/radiolaria-radik/blob/9b9ecd32d175da7c30d6ce7e42184f4b41828a10/docs/public/evidence/station-workshop-live-u3/README.md)
3. An independent engineer uses the kit to build, install and activate a domain. Another owner accepts its signed reply for the correct request, rejects it for a different request and reopens its receipt after restart. The exchange should work through the existing interface and kernel. A subsequent acceptance check will keep two owner-activated domains serving at the same time while the owner uses Home. Each domain retains its own authority, permitted data and model-call accounting. A general question can discover another owner's available service, or report that no such service was found.

**When a field question arises.** Use independent installations on one Mac for the application work above. A new network route, a guest's first launch or a different owner's provider account warrants a targeted field check when it matters. The 21.2 field purchase remains evidence for the three Macs and networks used in that session. Visual redesign and kernel research are separate workstreams.

---

## Historical roadmap · 22 November 2026

The following milestones and status labels describe the Mac preview as it stood on that date.


Radik had a published Mac preview with the Green browser workspace and Liquid Transfer Station. The next step at that time was to establish the complete live path on that exact package and on another person's Mac, then broaden the work and participants it can support.

The roadmap follows evidence from each version. [Evidence and status](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) keeps implementation, controlled experiments, recorded live work and pending checks separate.

## Published: Green + Liquid Transfer Station Mac preview

The [22 November preview](https://github.com/AAkhtanin/radiolaria-radik/releases/tag/mac-green-station-preview-20261122) packages CPython 3.14.5, dependencies and the browser entry. Its source is pinned at [`8622a8b`](https://github.com/AAkhtanin/radiolaria-radik/tree/8622a8b0cd17d65a7615db559a37fa9a557577e1). On the checked Apple Silicon environment, a relocated package launched, created a workspace, retained a draft and two selected files across Green–Station navigation, displayed changing synthetic readings and closed normally. That check used zero model attempts.

The [earlier recorded exhibition](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station) and [controlled Green exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) show work and outcomes with their own versions and conditions. The November preview's immediate checkpoints were:

1. Sign in with a live account and submit a file task through **Send**.
2. Inspect the result and finish the session normally.
3. Complete a connected station investigation with an explicit allowance.
4. Repeat installation, own-account sign-in and the first task on a **second physical Mac**.

The [18 November terminal Mac Pilot](https://github.com/AAkhtanin/radiolaria-radik/releases/tag/mac-pilot-20261118) remains a historical release. Its independent-Mac question was carried forward to the November preview.


## 1. Start a fresh session without an engineering handoff

**Available:** a browser launcher, workspace creation and separate live-session controls. A controlled continuation record also preserves earlier role replies and native returns while an eligible waiting role continues after same-account sign-in.

**Next check:** exercise a full live task, normal close and another session in the published package. Interruption, expiry, budget exhaustion and uncertain provider delivery must retain their own outcomes and cumulative accounting.

**Ready when:** the recorded sequence shows which state was reused, which checks were fresh, whether a request was sent and how closure completed. Reopening does not reset consumed permissions or silently repeat an uncertain action.

## 2. Install Radik on another Mac

**Published:** an Apple Silicon package containing its Python runtime and dependencies. The observed environment is macOS 26.5.2 with Chrome on the author's machine.

**Next check:** another person downloads the named release asset, opens it in a writable folder, signs in with their own account, supplies a task, inspects its outcome and closes the service. Their installation uses its own state and permissions.

**Ready when:** that independent path has a versioned record. Other hardware, OS versions and browsers gain support through their own checks. Update and removal behavior must preserve the data the user chooses to retain.

## 3. Make the existing work easier to follow

**Published:** Green, station navigation and the recorded offline exhibition. The interface already gives readers an entry into tasks, sources and station cases. The local package check confirms navigation and draft retention.

**Next check:** follow an actual live task through the new package, including its returned role products, local work, result and closure. Use the cases to improve explanations where a first-time reader cannot tell what is waiting or what happened.

**Ready when:** a colleague can distinguish proposal, calculation, local acceptance, receipt and fresh measurement, and can find the record behind each displayed claim. Public exports retain those distinctions and exclude private credentials and source material that has not been approved for sharing.

## 4. Support more tasks and variable work structures

**Observed in a controlled Green exercise:** an amended inventory source causes branch B to request child B1 for a unit conversion; B consumes its result and the parent reaches 36 pieces. Removing the conversion source leaves that conversion unsupported. This is a concrete nested-work example beyond the old terminal route description.

**Next checks:** different user questions, source revisions and permitted work depths should produce actual dependencies and returned values under the displayed limits. The number and nesting of works must follow the admitted task and budget.

The U1–U4 foundation supplies typed composition, continuation, bounded capability acquisition and integrated obligations. These identifiers name development steps in the reference architecture. The [work and branching](https://github.com/AAkhtanin/radiolaria-radik/wiki/work-and-branching) page relates that foundation to the newer observation without promising unrestricted recursion.

**Ready when:** the examples cover varied shapes, a missing required result blocks the right consumer, useful retained work remains correctly bound and all cumulative limits remain visible. Each broader capability needs its own contract and observation.

## 5. Bring independent Radiks together locally

**Planned product experiment:** independent local installations represent a customer, pizzeria, courier and bank. Each has its own state, local Root and permission to act. The customer chooses dinner; the pizzeria offers a menu; the courier supplies delivery conditions; the bank decides whether a training payment is allowed.

Earlier peer and MultiRoot reference profiles provide related evidence. They do not establish that the current Mac package already runs this complete multi-installation scenario.

**Ready when:** independent installations complete the scenario, retain distinct decisions, handle repeated messages without duplicate effects and expose unavailable participants as unavailable. Useful evidence can cross a boundary without carrying another owner's permission with it.

## 6. Connect participants through an external DRS

**Planned:** discovery and permitted exchange between independently operated Radiks over the network. The current station's LocalDRS experiment concerns local retained material. A shared external service needs its own transport, identity, disclosure, freshness, revocation and recovery behavior.

The longer-term pilot objective remains participants in different places exercising one bounded scenario. A participant count is a planning target until a measured service supports it.

**Ready when:** clean installations can complete one scenario across the network, including delayed or repeated delivery, participant departure and service restart. Each owner retains local authority. Transfer volume, latency and cost are measured before expanding the trial.

## Keep continuity and cost visible throughout

Preparation, model waiting, local computation, verification, persistence and shutdown need distinct measurements. Human waiting has its own scope. A faster read of history does not justify dropping a current permission, source or one-use check.

Every milestone closes with an identified version, the observed path and the remaining check. The roadmap supplies acceptance conditions rather than unverified delivery dates.