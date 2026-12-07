# First-run Precheck prompts

These prompt issues a report about whether an Office Add-in contains a first-run experience as required by Microsoft Marketplace.

There are two prompt files:

* **FirstRunPrecheck-AppPackage.md** — for add-ins that use the unified (JSON) manifest and an app-package ZIP file.
* **FirstRunPrecheck-AddinOnlyManifest.md** — for add-ins that use the add-in-only (XML) manifest. Supply the XML manifest file directly; no app-package ZIP file is required.

## Applies to

* Office add-ins

## Prerequisites

Either GitHub Copilot or another AI environment/interface that can do the following:

* Open a ZIP file and read the files in it (for the unified-manifest prompt).
* Read a local XML file (for the add-in-only manifest prompt).
* Get a file from an HTTP(S) URL and read it.
* Write a file and save it to the local computer.

To install GitHub Copilot enter the following in a Command Prompt, terminal, or bash shell.

```
npm install -g @github/copilot
```

## Use the tool

1. Clone or download the Office-Developer-Tools repo, or download the prompt file appropriate to your manifest: `FirstRunPrecheck-AppPackage.md` for the unified manifest or `FirstRunPrecheck-AddinOnlyManifest.md` for the add-in only manifest.
2. Start the add-in's web application. It can be hosted on localhost or remotely. If you start it with the F5 key in Microsoft 365 Agents Toolkit, or by running `npm start` in a toolkit terminal, command prompt, bash shell, or Mac Terminal, then the next step is done for you.
3. If your add-in uses the unified manifest for Microsoft 365, Use a ZIP utility to zip up the manifest and other app package files into an app package file. (If the add-in uses the add-in only manifest, skip this step.)
4. Start your AI environment or interface. For GitHub Copilot chat, open **View** -> **Chat** in Visual Studio Code. For GitHub Copilot CLI, open a Command Prompt, terminal, or bash shell, and run `copilot`.
5. When GitHub Copilot (or preferred AI environment) has finished starting up, prompt it to use the appropriate prompt file to examine the add-in for compliance. Provide the paths to both the instruction file and the input file.

   **Unified manifest example:**

   ```text
   Using the instructions in the file C:\Office-Developer-Tools\prompts\First-Run-Precheck\FirstRunPrecheck-AppPackage.md, evaluate whether the Office add-in in the package file C:\Users\YOUR-ID\AppData\Local\Temp\manifest.zip complies with the requirement that it have a first-run experience.
   ```

   NOTE: If you're sideloading an add-in created with Microsoft 365 Agents Toolkit or Yo Office on a Windows computer, the app package file is at `C:\Users\YOUR-ID\AppData\Local\Temp\manifest.zip`.

   **Add-in only manifest example:**

   ```text
   Using the instructions in the file C:\Office-Developer-Tools\prompts\First-Run-Precheck\FirstRunPrecheck-AddinOnlyManifest.md, evaluate whether the Office add-in described by the manifest C:\MyAddin\manifest.xml complies with the requirement that it have a first-run experience.
   ```

6. Your AI environment may prompt you to grant it permissions. GitHub Copilot prompts you several times to approve its actions. Select Yes/Allow for all of them.
7. GitHub Copilot will present its report to the screen and ask you to approve saving it. If you select Yes/Allow, then the report file `FirstRunReport.md` is saved in the current folder, unless you specified a different path in the prompt.

## Solution

| Tool | Author(s) |
| --- | --- |
| First-run Precheck prompts | Microsoft |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | July 29th, 2026 | Initial release |
| 1.1 | December 4th, 2026 | Added separate prompt for the add-in only manifest. |

<img src="https://pnptelemetry.azurewebsites.net/pnp-officeaddins/prompts/First-Run-Precheck" />
