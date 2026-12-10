# Open Radik Green on your Mac

**Earlier preview · 22 November 2026.** For the current Apple Silicon version, use the [Green 21.3 first-launch guide](https://github.com/AAkhtanin/radiolaria-radik/blob/main/docs/public/online-pizzeria-21-3/README.md).

**Download the preview, open Green and bring a question of your own.** The package includes the Green workspace and Liquid Transfer Station, together with CPython 3.14.5 and its dependency wheels.

**[Download Radik Green + Liquid Transfer Station](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/Radik_Green_Station_Mac_Preview_20261122.tar.gz)** · [Release](https://github.com/AAkhtanin/radiolaria-radik/releases/tag/mac-green-station-preview-20261122) · [FAQ](https://github.com/AAkhtanin/radiolaria-radik/wiki/faq)

The checked environment is **Apple Silicon, macOS 26.5.2 (25F84), Chrome 157.0.8103.80**. The bundled runtime supplies Python; a separate Homebrew installation is unnecessary for this package. Other Mac configurations need their own check.


## 1. Open your workspace

1. Download `Radik_Green_Station_Mac_Preview_20261122.tar.gz` using the link above.
2. Extract the **entire archive** into a writable folder where you intend to use it.
3. Open the extracted `Radik Green Station` folder.
4. Open `OPEN_RADIK.command`.
5. In Green, read the displayed local policy.
6. Choose **Create workspace** when the workspace form appears.

Keep the package's extracted files together. The launcher uses the bundled interpreter and prepares its local dependency environment. The generated source archives on GitLab are a different download from this installer.

Creating a workspace prepares local state. Live model access has its own control in section 4.

## 2. Prepare a task

1. Choose **New task**.
2. Enter your question.
3. Choose **Choose files** and select the intended documents.

For a first question, the package's `examples` folder contains `flight_cedar.txt` and `flight_harbor.txt`. You can ask:

> Which airline costs less with one checked bag, and what is the difference?

Read the selected files before sending. The [inventory exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) is another example; its page includes the complete input records.

## 3. Visit the station and return

1. Choose **Liquid Transfer Station**.
2. Inspect the changing synthetic readings and their quality indicators.
3. Choose **Open Green cockpit**.
4. Check that your draft and selected files are still present.

This navigation and draft-retention path was observed in the released package without model attempts. Updating instrument readings alone does not indicate that a model investigation is running.

## 4. Connect your account and send the task

The following controls are documented in the released application. Live sign-in and task submission on this exact package remain part of the next acceptance check.

1. Choose **Start live session**.
2. If Radik requests account access, use the owner sign-in control displayed by the application.
3. In the official provider page opened in your browser, check the account and requested Codex access, then complete sign-in if you want to proceed.
4. Return to Green and wait for the live session's ready status.
5. Choose **Review task and files**.
6. Read the material shown for sharing with the model provider.
7. Choose **Send** when that material and the task are correct.
8. Open the saved task to inspect its outcome and available work records.

An existing valid authorization may make a new sign-in unnecessary. The provider controls its sign-in page. Keep your account credentials and local callback URL private. The reviewed task material may cross the model-provider boundary when you submit it.

## 5. Authorize a station investigation

With a live session ready:

1. Open **Liquid Transfer Station**.
2. Read **Role attempts for this shift**.
3. Set the budget within the displayed allowance.
4. Choose **Authorize and start shift**.
5. Follow a case's timeline for actual role returns, local work and its recorded outcome.

The option **Permit local training actions, including pause of P1 transfer** grants simulated actions in this training station. It is separate from observation and should match the exercise you intend to run. It does not connect the preview to physical equipment.

If a waiting case offers **Sign in and continue this role**, the documented path uses the same account in an eligible session. **Keep evidence and stop this case** records a decline. Preserve the recorded outcome when a task stops or a provider response is uncertain.

## 6. Finish normally

1. For an active shift, choose **Stop shift**.
2. Choose **End live session** when available.
3. Choose **Quit cockpit** to close the local service.

**Open Green cockpit** is the route back to file tasks while keeping the workspace. Use the shutdown controls when you intend to finish the session.

## What was checked in this package?

| Observed in the local Mac check | Next checks |
| --- | --- |
| Relocated package launched on the stated Apple Silicon environment | Another physical Mac |
| New workspace and two selected files | Sign-in with the user's own account |
| Draft and file selection survived station navigation | Submission through **Send** |
| Synthetic readings advanced | A complete connected station investigation |
| Service closed normally; zero model attempts | Recorded result, continuation and normal closure after live work |

The local test launched the service and inspected it in Chrome. It did not exercise a new live account or spend provider attempts. Recorded investigations elsewhere in the Wiki have their own earlier versions and conditions.

If startup fails, retain the visible error, package version, Mac model and OS version. A first report should identify the point reached: launcher, workspace, sign-in, submission or case outcome. Keep credentials and private source files out of the report.

## Package identity

- Release: `mac-green-station-preview-20261122`.
- Source: [`8622a8b`](https://github.com/AAkhtanin/radiolaria-radik/tree/8622a8b0cd17d65a7615db559a37fa9a557577e1).
- Installer size: **31,374,669 bytes**.
- Installer SHA-256:

```text
e3f8b77166f3ca70a3b91eea7db07f8fab5913e2586c383f42d537341ce1d7a4
```

[Curator XML](https://github.com/AAkhtanin/radiolaria-radik/releases/download/mac-green-station-preview-20261122/green-station-curator.xml) supplies the version map and reading route for an engineer or AI assistant. [Evidence and status](https://github.com/AAkhtanin/radiolaria-radik/wiki/evidence-and-status) separates this package check from the historical station operation and controlled experiments.

[Explore Liquid Transfer Station](https://github.com/AAkhtanin/radiolaria-radik/wiki/liquid-transfer-station) · [Try the inventory exercise](https://github.com/AAkhtanin/radiolaria-radik/wiki/green-file-task) · [Wiki home](https://github.com/AAkhtanin/radiolaria-radik/wiki/Home)
