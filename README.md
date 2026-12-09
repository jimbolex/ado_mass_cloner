# Azure DevOps User Story Mass Cloner

A PowerShell utility for cloning multiple **Azure DevOps User Stories** from one or more text files. Designed for backlog administrators and other authorized Azure DevOps users. PowerShell experience helps, but is not required to follow this guide.

> **Distribution format:** The supported deliverable is the `.ps1` script. Building an `.exe` is optional and user-managed; see [Optional EXE conversion](#optional-exe-conversion-advanced).
>
> **Before running:** Cloning creates real work items. Test against an approved project/area/iteration and review your organization's permissions and change procedures.

## Quick start

1. Download the script, `config.xml`, and (optionally) the input template. Keep the script and active configuration together.
2. Fill in the XML settings, especially the Azure DevOps organization, project, destination paths, input folder, retry settings, and authentication method.
3. Choose **EntraID** (recommended; requires Azure CLI) or **PAT** (prompted at execution).
4. Place one or more `.txt` files containing source User Story IDs in the configured input folder.
5. Open PowerShell in the script folder and run:

   ```powershell
   & '.\Azure DevOps User Story Mass Cloner.ps1'
   ```

6. Review the console summary and the timestamped `.txt` report in the configured Done folder.

## Capabilities and boundaries

- Reads **all `.txt` files** in the input folder, even when the optional template is enabled.
- Accepts one ID per line or comma-separated IDs; ignores blank lines and comments after `#`; warns about nonnumeric values; deduplicates IDs within a run.
- Clones **User Stories**, not arbitrary work-item types.
- Copies the source **Acceptance Criteria**, **Tags**, and **Parent** relation when available; adds a **Related** link back to the source.
- Uses destination **Area Path** and **Iteration Path** from XML.
- Transforms titles: when `ReplaceQAWithUAT=true` and the title contains standalone `QA`, replaces it with `UAT` (also in the description); otherwise increments a trailing `- [Part N]` or appends `- [Part 2]`.
- Adds a warning description if the source description is empty.
- Optionally downloads, reuploads, links, and verifies attachments.
- Handles transient HTTP/network errors with controlled retries; does **not** blindly repeat a clone-creation POST or attachment-upload POST.
- Uses a temporary `MCO_<GUID>` tag to locate a clone after an ambiguous creation response, then attempts to remove the marker while preserving other tags.
- Reports `Success`, `PartialSuccess`, `Failed`, or `Unconfirmed`, including original `AssignedTo`, attachment counts, and short `Details`.

**Not copied:** The script does not explicitly copy every source field, assignee, state, child link, or arbitrary relation. `AssignedTo` is reported from the **source**; it is not assigned to the clone by this script. Verify any additional requirements manually.

## Prerequisites

- Windows computer with **PowerShell**; PowerShell 7 was used during development/testing. Verify with `$PSVersionTable.PSVersion`.
- Access to the configured Azure DevOps organization and project, including permissions to read source User Stories, create destination work items, edit tags/relations, and upload/link attachments when enabled.
- Local folders or a locally synchronized corporate OneDrive folder as configured. A SharePoint web URL alone is **not** a filesystem path.
- For **EntraID**: Azure CLI installed, and an account permitted to authenticate in the **tenant linked to the Azure DevOps organization**. This can be different from your employer's primary Microsoft 365 tenant.
- For **PAT**: a valid **organization-scoped** PAT with least-privilege Work Items permissions. The current script asks for the PAT on each run and does **not** store it in XML.

## Folder layout and setup

Example (adapt to your actual configuration):

```text
MassCloner/
  Azure DevOps User Story Mass Cloner.ps1
  config.xml
  Input/
    US To Clone.txt
    Jimmy.txt
  Template/
    US To Clone Template.txt
  Done/
```

- `Input` must exist before execution; the Done directory can be created by the script.
- In **local mode**, relative folder paths are resolved from the script's directory.
- In **OneDrive mode**, input and Done paths are joined to the `OneDriveCommercial` environment variable. Use paths relative to the synchronized OneDrive root, and ensure files are available locally.
- The template's configured `Folder` can be relative to the script directory or absolute.
- When enabled, the template file is validated before cloning and copied to the input folder as `US To Clone.txt` **after** processing. The template is a helper, **not mandatory**.
- **Important:** After an execution with valid numeric IDs, the current script archives the run's **results table**, deletes **all discovered input `.txt` files**, and restores the template if enabled. Even a file containing no usable IDs can be deleted when another file supplies valid IDs. Prepare/save all inputs before starting, avoid editing during execution, and keep a backup of requests you may need to reuse. The Done report is not a reusable ID input file.

## Configuration reference (`config.xml`)

The distributed XML contains comments explaining each setting. Replace the comment-only content of the applicable elements with real values. This **illustrative example** uses sample values, not production settings:

```xml
<Configuration>
  <Authentication>
    <Method>EntraID</Method>
    <TenantId>00000000-0000-0000-0000-000000000000</TenantId>
  </Authentication>
  <AzureDevOps>
    <OrganizationUrl>https://dev.azure.com/your-organization</OrganizationUrl>
    <Project>YourProject</Project>
  </AzureDevOps>
  <Destination>
    <AreaPath>YourProject\Team</AreaPath>
    <IterationPath>YourProject\Sprint</IterationPath>
  </Destination>
  <CloneOptions>
    <CopyAttachments>true</CopyAttachments>
    <ReplaceQAWithUAT>false</ReplaceQAWithUAT>
    <DelayBetweenStoriesSeconds>2</DelayBetweenStoriesSeconds>
  </CloneOptions>
  <UserStoriesSource>
    <UseLocalFolder>true</UseLocalFolder>
    <UseTemplate>true</UseTemplate>
    <Template>
      <Folder>Template</Folder>
      <FileName>US To Clone Template.txt</FileName>
    </Template>
    <LocalFolder>
      <InputFolder>Input</InputFolder>
      <DoneFolder>Done</DoneFolder>
    </LocalFolder>
    <OneDrive>
      <InputFolder>TeamFolder\Input</InputFolder>
      <DoneFolder>TeamFolder\Done</DoneFolder>
    </OneDrive>
  </UserStoriesSource>
  <Retry>
    <RetryAttempts>3</RetryAttempts>
    <RetryDelaySeconds>2</RetryDelaySeconds>
  </Retry>
</Configuration>
```

| Setting | Meaning |
| --- | --- |
| `Authentication.Method` | `EntraID` or `PAT` (the script's two supported choices). |
| `Authentication.TenantId` | Entra tenant **associated with the Azure DevOps organization**; used only for Entra ID. |
| `AzureDevOps.OrganizationUrl`, `Project` | Organization base URL and project containing the source IDs and destination work items. |
| `Destination.AreaPath`, `IterationPath` | Existing destination classification paths; must be valid for the project. |
| `CloneOptions.CopyAttachments` | `true` to copy and verify source attachments; otherwise `false`. |
| `CloneOptions.ReplaceQAWithUAT` | `true` to apply QA-to-UAT title/description transformation when the title contains `QA`. |
| `CloneOptions.DelayBetweenStoriesSeconds` | Delay between stories, not after the last story. |
| `UserStoriesSource.UseLocalFolder` | `true`: use `LocalFolder`; `false`: use paths under `OneDriveCommercial`. |
| `UserStoriesSource.UseTemplate` | Enables template validation/restoration; independent `.txt` files still work. |
| `Template.Folder`, `Template.FileName` | Location and filename of the optional reusable template. |
| `LocalFolder.InputFolder`, `DoneFolder` | Local input and report directories. |
| `OneDrive.InputFolder`, `DoneFolder` | Paths relative to the locally synchronized corporate OneDrive root. |
| `Retry.RetryAttempts` | Maximum **total attempts** for applicable operations (e.g. `3` means initial attempt plus up to two retries). |
| `Retry.RetryDelaySeconds` | Initial retry wait; HTTP retry uses exponential backoff (e.g. 2 then 4 seconds). |

> Avoid changing XML element names. In particular, the actual property is `Retry.RetryAttempts`, **not** `Retry.MaxAttempts`.

## Authentication option A: Microsoft Entra ID via Azure CLI (recommended)

Azure CLI uses the signed-in user's identity. The utility requests an Azure DevOps Bearer token and checks its expiration before each User Story; it can obtain another token when expiration is near. The user still needs Azure DevOps permissions. Interactive login may be required again if the Azure CLI session has expired or company policy requires it.

### Install Azure CLI on Windows

1. Open PowerShell or Windows Terminal. Confirm WinGet is available:

   ```powershell
   winget --version
   ```

2. Install the official package (subject to corporate software policy):

   ```powershell
   winget install --exact --id Microsoft.AzureCLI
   ```

3. **Close and reopen** PowerShell/VS Code. If needed, sign out of Windows and back in to refresh inherited environment variables.
4. Confirm:

   ```powershell
   az --version
   Get-Command az
   where.exe az
   ```

   If WinGet is unavailable or restricted, use the official [Azure CLI installation guide](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest) and an approved installer.

### Check PATH if `az` is not recognized

1. In a terminal where `az` **does** work, run:

   ```powershell
   (Get-Command az).Source
   ```

2. Note the parent folder of `az.cmd`. A common installation path is:

   ```text
   C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin
   ```

3. In the terminal where it does **not** work, inspect:

   ```powershell
   where.exe az
   $env:PATH -split ';'
   ```

4. For a **temporary test in the current session only**, append the actual installation directory:

   ```powershell
   $env:PATH += ';C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin'
   az --version
   ```

5. If that fixes it, check Windows **Environment Variables → User variables → Path** and **System variables → Path**. Add the directory only if it is genuinely missing; **do not replace existing entries or add duplicates**. Reopen terminals and VS Code; sign out/in if needed. Respect managed-device policies.

### Sign in to the correct tenant

The tenant used for Azure DevOps may differ from your corporate Microsoft 365 tenant. Find the linked directory in Azure DevOps **Organization settings → Microsoft Entra ID**, or ask the organization administrator. Do not guess a tenant ID.

```powershell
az login --tenant 'YOUR-AZURE-DEVOPS-TENANT-ID' --allow-no-subscriptions
az account show --query tenantId --output tsv
```

- Select the entry for the intended tenant if prompted.
- **No Azure subscription is required just to access Azure DevOps** when your account is authorized there; `--allow-no-subscriptions` accommodates that case.
- Confirm the selected tenant matches the Azure DevOps organization's linked tenant.
- If your identity cannot sign into that tenant, contact the administrator; do not bypass corporate access policies.

To verify token acquisition **without printing the token**:

```powershell
$tokenInfo = az account get-access-token `
  --tenant 'YOUR-AZURE-DEVOPS-TENANT-ID' `
  --resource 499b84ac-1321-427f-aa17-267ca6975798 `
  --output json | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($tokenInfo.accessToken)) {
    throw 'Could not obtain an Azure DevOps token.'
}
'Azure DevOps token acquired.'
Remove-Variable tokenInfo
```

Then set `Authentication.Method` to `EntraID` and fill in `TenantId`. The script itself obtains the token; you do **not** paste the token into XML.

**Token lifetime:** The utility uses Azure CLI expiration metadata and refreshes when less than five minutes remain **between** User Stories. It does not refresh in the middle of a single long-running API operation.

## Authentication option B: Personal Access Token (PAT)

Use this if Azure CLI is unavailable or not approved. The script **prompts securely for a PAT on each run**. It does not currently provide one-time encrypted PAT storage.

1. Sign in to your Azure DevOps organization in a browser.
2. Open **User settings → Personal access tokens → + New Token**.
3. Give the token a descriptive name; choose the **specific organization**, not a global scope.
4. Choose a suitable expiration and the minimum required scope. For this utility, **Work Items: Read & write** is the relevant scope for creating/updating work items and links; verify required access with your Azure DevOps administrator and company policy.
5. Create the token and copy it to an approved password manager. The token value is shown only when created.
6. Set `Authentication.Method` to `PAT`. At execution, paste the PAT into the secure prompt (input is hidden).
7. When the PAT expires or is revoked, create a replacement and use it at the next prompt.

**Security:** Treat PATs like passwords. **Never put a PAT in `config.xml`, the script, the template, screenshots, logs, or a Git repository.** Do not share tokens in support requests. Prefer Entra ID where available. Azure DevOps is retiring **global** PATs; organization-scoped PATs are the appropriate PAT form. See [Microsoft's PAT guidance](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops).

## Prepare User Story input files

The supplied `US To Clone Template.txt` explains these formats. Any `.txt` file in the configured input folder can be used; the template is **optional**.

One per line:

```text
24099
25185
```

Or comma-separated:

```text
24099, 25185
```

Comments are ignored:

```text
# QA stories
24099 # first source
25185
```

- Numeric IDs are parsed; existence is checked later through Azure DevOps. A nonexistent numeric ID appears as a failed result.
- Non-numeric values generate a warning and are not included in the result table.
- Duplicated IDs are processed once per run, even across files.
- You can add your own `Jimmy.txt`, `TeamA.txt`, etc. alongside `US To Clone.txt` whether or not the template feature is enabled.
- If multiple people edit a shared template, save carefully and coordinate changes to avoid overwriting IDs. A separate `.txt` is an available alternative, not a requirement.
- Prepare and save inputs **before** running; do not edit input files during processing.

## Running and interpreting results

From a PowerShell terminal opened in the folder containing the script:

```powershell
& '.\Azure DevOps User Story Mass Cloner.ps1'
```

If execution policy blocks the script, inspect `Get-ExecutionPolicy -List`, confirm the source is trusted, and follow your organization's approved policy or signing procedure. Do not globally disable security controls. See [PowerShell execution policy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.6).

The utility validates folders/template, parses input IDs, authenticates if there is at least one ID, clones sequentially, then writes a timestamped Done report. A sample row structure is:

```text
SourceId CloneId AttachmentsFound AttachmentsCopied AttachmentsFailed Status AssignedTo Details
24099    181210  1                1                 0                 Success ...        OK
```

| Status | Meaning | What to do |
| --- | --- | --- |
| `Success` | Clone and requested post-creation operations completed. | Verify the destination if needed. |
| `PartialSuccess` | Clone ID is confirmed, but cleanup/attachments/another later step had an issue. | **Do not reclone blindly.** Inspect the existing Clone ID and Details. |
| `Failed` | Operation failed without a confirmed clone ID (e.g. nonexistent source). | Review Details and the console error; determine whether retry is appropriate. |
| `Unconfirmed` | Creation POST outcome was ambiguous; MCO lookup could not confirm a clone. | **Do not rerun blindly.** Search for the `MCO_<GUID>` from the console/error before attempting again. |

`AssignedTo` is the source work item's assigned person. `Details` is intentionally brief. The Done `.txt` report contains the formatted table, **not full stack traces or a replayable list of IDs**. Preserve console output separately if detailed diagnostics are needed, without recording tokens.

### Retry and duplicate protection

- Known transient HTTP codes include `408`, `429`, `500`, `502`, `503`, `504`; recognized network exceptions can also be retried.
- Retry delays use exponential backoff based on XML settings. Permanent failures such as `404` are not retried.
- Clone creation uses a temporary `MCO_<GUID>` tag. If the POST response is lost, the script searches for that tag instead of issuing a second creation POST. If still uncertain, it reports `Unconfirmed` for manual review.
- Attachment upload is not blindly retried; attachment-link PATCH can verify the relation before retrying.
- MCO cleanup removes only the operation-specific tag and verifies its removal; a cleanup failure may produce `PartialSuccess`.
- This protection applies to ambiguous responses **within the current run**. It is not a guarantee against duplicate clones after a crash, interrupted execution, or manual rerun of the same source ID.

## Troubleshooting

| Symptom | Check / action |
| --- | --- |
| `config.xml` missing despite file being present | **Filename mismatch:** Verify that the script references the correct configuration filename, for example, `config.xml` instead of `config - Dev.xml`. Ensure the filename in the script matches the actual configuration file. |
| `az` not recognized | Install Azure CLI, reopen VS Code/terminal, check `where.exe az` and PATH; sign out/in if environment remains stale. |
| Azure CLI says no subscriptions | Sign into the Azure DevOps-linked tenant with `az login --tenant ... --allow-no-subscriptions`. |
| HTTP `203`, HTML sign-in page, or empty Work Item fields | Bearer token may be issued by the wrong tenant. Verify Azure DevOps organization tenant and CLI tenant; confirm the response is Work Item JSON, not HTML. |
| Entra token cannot be obtained | Confirm CLI installation, tenant ID, session, corporate MFA/access policies; run `az login --tenant ... --allow-no-subscriptions`. |
| PAT unauthorized/expired | Check token organization, expiry, Work Items scope, and user's actual Azure DevOps permissions. |
| Source User Story not found | Check numeric ID and access to the source project. A `404` is not a transient retry case. |
| `Unconfirmed` creation | Do not rerun blindly; use the MCO marker to investigate Azure DevOps for a possibly created clone. |
| `PartialSuccess` | Open the reported Clone ID; inspect MCO cleanup and attachment counts before considering any follow-up. |
| Missing input IDs | Ensure files were saved and locally synchronized before running. Check all `.txt` files and comments; the script deletes discovered inputs after a completed run with numeric IDs. |
| OneDrive folder not detected | Check corporate OneDrive sync and `OneDriveCommercial` environment variable; use local mode if appropriate. |
| Invalid Area/Iteration Path | Use paths that already exist in the destination project and for which the user has permission. |
| Output columns look uneven | View the Done `.txt` in a monospaced font and sufficiently wide editor window. |

## Optional EXE conversion (advanced)

**The PowerShell `.ps1` is the official distribution format.** An EXE is optional for individuals who prefer double-click launching. Conversion is **not** a security mechanism, and it does not remove Azure CLI, tenant access, or external configuration dependencies.

### Compatibility note: tested successfully

The community [PS2EXE project](https://github.com/MScholtes/PS2EXE) supports **PowerShell 5.x-compatible scripts**. Although this utility was developed and tested as a `.ps1` under PowerShell 7, **conversion to `.exe` and execution of the converted utility were successfully tested** after fixing application-directory resolution. This confirms the tested scenario, not universal compatibility across every computer or configuration.

The key fix is to avoid relying solely on `$PSScriptRoot`, which can be empty in a PS2EXE executable. Place this at the beginning of the script, before reading the configuration:

```powershell
if ([string]::IsNullOrWhiteSpace($PSScriptRoot)) {
    $appRoot = [System.AppDomain]::CurrentDomain.BaseDirectory
}
else {
    $appRoot = $PSScriptRoot
}
```

Then use `$appRoot` instead of `$PSScriptRoot` when building the `config.xml` path and resolving relative folders in `Resolve-FolderPath`:

```powershell
$configPath = Join-Path $appRoot 'config.xml'
# In Resolve-FolderPath, for relative paths:
$resolvedFolder = Join-Path -Path $appRoot -ChildPath $FolderPath
```

Keep the actual configuration filename consistent with the distributed files. If the EXE opens and closes too quickly to read an error, run it from an existing PowerShell terminal:

```powershell
& '.\Azure DevOps User Story Mass Cloner.exe'
```

The EXE still needs the external XML, input/template folders, and Azure CLI when Entra ID authentication is selected. Test both execution formats after any code changes.

### Step-by-step EXE build

1. Work on a **copy** of the project, not the committed production script. Back up the working `.ps1` and configuration.
2. Open PowerShell and check your version:

   ```powershell
   $PSVersionTable.PSVersion
   ```

3. If company policy permits installing third-party modules, review the PS2EXE source and install from PowerShell Gallery:

   ```powershell
   Install-Module ps2exe -Scope CurrentUser
   Get-Command Invoke-ps2exe
   ```

   Follow prompts to trust the repository only after verifying the publisher/source under your organization's policy. The project also offers a GUI (`Win-PS2EXE`).
4. In a **test folder** containing a copy of the script, compile a **console-enabled** executable:

   ```powershell
   Invoke-ps2exe -inputFile '.\Azure DevOps User Story Mass Cloner.ps1' `
     -outputFile '.\Azure DevOps User Story Mass Cloner.exe'
   ```

5. Keep the **correctly named active XML configuration**, template, and input folders accessible to the executable. PS2EXE does not automatically bundle those external files. Verify how the compiled program locates its working directory and config file; if necessary, adapt the script to locate files relative to the executable directory, and retest the `.ps1` separately.
6. From a terminal in the EXE's folder, test a harmless setup case (e.g. empty input) first, then one approved User Story in a test destination. Check console output, PAT prompt/Entra token acquisition, attachment handling, Done report, and template restoration.
7. Only after successful validation, consider double-click execution. **Do not use `-noConsole`** for this script: it relies on console messages and a secure PAT prompt. If the window closes too quickly, run the EXE from a terminal to read the output.
8. If antivirus, SmartScreen, or corporate application control blocks the EXE, follow your IT approval/signing process. Do not disable endpoint protection.

**Known limitations:** PS2EXE wraps PowerShell code; it is not native compilation or code obfuscation. Do not embed credentials. The target machine must still meet runtime and external dependency requirements. Windows PowerShell 5.x compatibility and `$PSScriptRoot` behavior require explicit validation. If the EXE proves troublesome, use the supported `.ps1` instead.

## Security and distribution checklist

- [ ] Confirm the active configuration filename and remove any developer-only values.
- [ ] Never commit PATs, Bearer tokens, CLI cache files, or sensitive console logs.
- [ ] Prefer Entra ID; use an organization-scoped, least-privilege PAT only when needed.
- [ ] Ensure users have permissions for the intended destination and attachment operations.
- [ ] Test with a small approved set of IDs before a large run.
- [ ] Back up input requests before execution; note that the script deletes discovered `.txt` files after processing.
- [ ] Review `PartialSuccess` and `Unconfirmed` manually before rerunning IDs.
- [ ] Verify any optional EXE build independently; do not assume it is equivalent to the `.ps1`.

## References

- [Microsoft: Install Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest)
- [Microsoft: Issue Entra tokens with Azure CLI for Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/cli/entra-tokens?view=azure-devops)
- [Microsoft: Use personal access tokens](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops)
- [Microsoft: PowerShell execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.6)
- [PS2EXE project and instructions](https://github.com/MScholtes/PS2EXE)

---

*Testing acknowledgment: `5 pag.pdf`, the extraordinarily patient attachment used during development and regression testing. May its pages finally rest.*
