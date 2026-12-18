# IISight pilot runbook for a closed network

This takes you from nothing to a working pilot: one central IISight on IIS, and agents on two or more web servers sending their IIS logs to it, all inside a network with no internet. Work through the steps in order. Each step says what to **Do**, what to **Expect**, and what to check **If not**, with a link to the part of the [README](../README.md) or [SPEC](SPEC.md) that explains more.

The pilot also closes the checks that only a real Windows server can do. Record them in [Hand checks to record](#hand-checks-to-record) as you go.

Names in this runbook are examples: `iisight.contoso.example` for the central server, `web01.contoso.example` and `web02.contoso.example` for the web servers, `CONTOSO\IIS Support` for the group of users, and `CONTOSO\jdoe` for the first Admin. Use your own.

## Before you start

You need:

- **A central server:** Windows Server with IIS, for the central IISight, and a TLS certificate for its host name, issued by a CA the web servers trust ([Requirements](../README.md#requirements)).
- **Two or more web servers:** Windows Server with IIS writing W3C logs. To see one application across servers, give the site the same name on each (for example `Orders`).
- **People:** an AD security group of the people who may use IISight, and the account of the first Admin ([Access](../README.md#access)).
- **Outside the closed network:** a machine with Docker Desktop and this repository, to build the packages.
- **A way to carry files in:** whatever your network allows (for example a scanned removable drive).

Later, when the packages are built inside the closed network (see [Not covered yet](#not-covered-yet)), the internal NuGet feed will also need `Microsoft.NETCore.App.Host.win-x64` 10.0.15. The packages built in step 1 already contain it.

## Outside the closed network

### Step 1: Build the packages

**Do:** in the repository on the build machine, run `./dev.sh ./verify.sh` from Git Bash.

**Expect:** it ends with `VERIFIED (full mode)`, and `artifacts/` holds `IISight-iis.zip` (the central app and `Install-IISight.ps1`) and `IISight-agent.zip` (the agent and its scripts).

**If not:** the gate prints each failed check by name; fix that first. Never carry in a package from a run that did not pass. To build only the packages, `./dev.sh deploy/iis/package.sh` and `./dev.sh deploy/agent/package.sh` do it ([On IIS](../README.md#on-iis)).

### Step 2: Record the checksums

**Do:** run `sha256sum artifacts/IISight-iis.zip artifacts/IISight-agent.zip` and write the two values on the transfer form, or in a text file that goes in separately from the packages.

**Expect:** two 64-character hexadecimal values, one per package.

**If not:** if `sha256sum` is missing, use PowerShell instead: `Get-FileHash -Algorithm SHA256 artifacts\IISight-iis.zip`.

### Step 3: Get the .NET installers

**Do:** from Microsoft's .NET 10 download page, download the offline installers:
- the **.NET 10 Hosting Bundle**, for the central server;
- the **.NET 10 runtime** (x64), for each web server.

Record their SHA256 values too.

**Expect:** two `.exe` files, each with the version you chose, and their checksums.

**If not:** the agent needs the .NET 10 runtime (`Microsoft.NETCore.App` 10.x), not the ASP.NET Core runtime alone. The central server needs the Hosting Bundle, which brings the ASP.NET Core Module ([Requirements](../README.md#requirements)).

### Step 4: Carry the files in

**Do:** copy the two packages and the two installers into the closed network. Then, on a machine inside, run `Get-FileHash -Algorithm SHA256 <file>` on each.

**Expect:** each SHA256 value matches the one recorded outside.

**If not:** don't use a file whose value differs. Copy it in again.

## Inside: the central IISight on IIS

### Step 5: Prepare the central server

**Do:**
- Install the .NET 10 Hosting Bundle.
- Import the TLS certificate into `LocalMachine\My` and note its thumbprint.
- Create the data and audit folders' parent, for example `D:\Apps\IISight`.

**Expect:** the Hosting Bundle is listed under installed programs, and `Get-ChildItem Cert:\LocalMachine\My` shows the certificate with its private key (`HasPrivateKey` is `True`).

**If not:** install the Hosting Bundle after IIS, not before; if IIS came later, run the Hosting Bundle installer again (repair). The installer in step 6 stops with a message if the ASP.NET Core Module V2 or the ASP.NET Core 10 runtime is missing.

### Step 6: Install IISight

**Do:** unpack `IISight-iis.zip` and run the installer from an elevated PowerShell in that folder:

```powershell
.\Install-IISight.ps1 -SiteName "IISight" -Port 443 -HostName "iisight.contoso.example" -CertificateThumbprint "<thumbprint>" `
    -DataPath "D:\Apps\IISight\data" -AuditLogPath "D:\Apps\IISight\audit" `
    -AllowedGroups "CONTOSO\IIS Support" -Admins "CONTOSO\jdoe"
```

**Expect:** it ends with `IISight is installed at ..., running as IIS AppPool\IISight` and names the settings file it wrote, `appsettings.Production.json` in the install folder.

**If not:** the script checks everything before it changes anything, and its message names the problem: not elevated, IIS missing, the Hosting Bundle missing, or a bad parameter. It is safe to run again, but it never changes an existing app pool, site, binding, or settings file: to correct a host name, port, or certificate, remove the site (and its certificate binding, `netsh http delete sslcert`) and run it again; to correct users, edit `appsettings.Production.json`. The certificate is bound after the site is created, so check the thumbprint before the first run. The parameters are explained under [On IIS](../README.md#on-iis).

### Step 7: Sign in

**Do:**
- Add the host name to DNS.
- As `CONTOSO\jdoe`, open `https://iisight.contoso.example/` in a browser on a domain-joined machine.
- Then, in PowerShell on that machine, run `Invoke-WebRequest -UseDefaultCredentials https://iisight.contoso.example/healthz`.

**Expect:**
- The Overview opens with no password prompt.
- The Admin link shows for `CONTOSO\jdoe`.
- `/healthz` answers 200.
- The Overview says no logs are configured yet.

**If not:**
- **A password prompt:** the browser does not treat the site as intranet. Add it to the Local intranet zone by group policy.
- **A 403 page:** the identity it shows is not in `Access:AllowedGroups` or `Access:AllowedUsers`. The group must be a security group ([Access](../README.md#access)).
- **A 500.30:** the app did not start. The Application event log has the reason, often a bad setting ([Configuration](../README.md#configuration)).

### Step 8: Turn agents on

**Do:** in `appsettings.Production.json` in the install folder, add `"Agents": { "Enabled": true }` at the top level beside `Access` (that is the setting `Agents:Enabled`). Save the file and recycle the `IISight` app pool. Leave `Agents:AutoApprove` off, so each agent waits for you.

**Expect:** the Admin page now has the sections **Agents** and **Enrollment tokens**.

**If not:**
- **No sections:** the setting is not read. Check the JSON is valid and the key is spelled `Agents` → `Enabled`.
- **The app stops at start:** agents need `Storage:DataPath`, which step 6 set ([Agents](../README.md#agents)).

### Step 9: Create an enrollment token

**Do:** on the Admin page, under **Enrollment tokens**, create a token named `Pilot web servers`, lasting 24 hours, for as many agents as you have web servers.

**Expect:** the token is shown **once**. Copy it into a password manager or your release tool's secret store, never into a file on a shared drive.

**If not:** a lost token can't be shown again. Revoke it and create another ([Agents](../README.md#agents)).

## Inside: agents on the web servers

Do steps 10 to 12 on each web server.

### Step 10: Prepare the web server

**Do:**
- Install the .NET 10 runtime.
- Check that the server trusts the central server's certificate: `Invoke-WebRequest https://iisight.contoso.example/api/agents/settings` (it has no key, so expect a refusal, not a TLS error).

**Expect:** the request fails with **401**, which means TLS works and the agent path is reachable.

**If not:**
- **A TLS or trust error:** import your CA's root into `LocalMachine\Root` on this server.
- **A timeout:** a firewall blocks port 443 to the central server.
- **404:** step 8 is not done, or the app pool was not recycled after it ([Security requirements](SPEC.md#security-requirements)).

### Step 11: Install the agent

**Do:** unpack `IISight-agent.zip` and run, in an elevated PowerShell in that folder, with the token in the environment only, never on the command line:

```powershell
$env:IISIGHT_ENROLLMENT_TOKEN = '<token from step 9>'
.\Install-IISightAgent.ps1 -ServerUrl 'https://iisight.contoso.example/' -Environment 'Pilot'
```

**Expect:** it prints `Enrolled. Approve this agent under Agents on the IISight Admin page, unless Agents:AutoApprove is on.` and ends with `The IISight agent is installed in ... and running as NT SERVICE\IISightAgent. Data: ...`. The script clears the token from the environment however it ends.

**If not:** the message names the cause; an enrollment problem comes after `Enrollment failed (exit 1):`.
- **`The .NET 10 runtime ... is missing`:** do step 10.
- **`This agent is not enrolled yet: set the environment variable IISIGHT_ENROLLMENT_TOKEN ...`:** set the token (first line above) and run it again.
- **`The enrollment token was refused (unknown, expired, revoked, or used up)`:** make a new token (step 9).
- **`The server could not be reached`:** check step 10.
- **`-ServerUrl must be an absolute https:// URL ...`:** fix the address.

Run the script again once fixed, with the token set again if it has not enrolled yet; it never enrolls twice. Add `-ServerCaThumbprint <40 hex>` to require your CA ([Agents](../README.md#agents)).

### Step 12: Approve the agent

**Do:** on the Admin page, under **Agents**, check the new agent's machine name and the address it enrolled from, then select **Approve**.

**Expect:** within about 5 minutes (at once if you restart the `IISightAgent` service) the agent shows a recent heartbeat and lists its sites (for example `Default Web Site`, `Orders`, and `HTTPERR`).

**If not:**
- **Still pending:** until approved it reads nothing and logs warning 2000 `... the agent waits for an Admin's approval. Trying again in N s.`, retrying with a backoff of up to 5 minutes. Those warnings are expected before approval.
- **No heartbeat 5 minutes after approval:** look in the web server's Application event log, source `IISight Agent` (warnings are 2000, start failures 3000).
- **A site under skipped sites:** the reason is given beside it, for example a log format other than W3C ([Agents](../README.md#agents)).

## Inside: first data

### Step 13: See the sources

**Do:** open the Overview and the **Log** list.

**Expect:**
- Under the heading `Pilot · <app> (W3C)`, each server's site appears as `WEB01 - Orders` (the server's machine name, then the site).
- Its requests show within a few minutes of IIS writing them.
- The Explorer lists them, newest first.

**If not:**
- **Nothing:** IIS writes its log with a delay (it buffers for up to a minute), so make a few requests to the site and wait.
- **A source shows `stale`:** its agent has been silent for five heartbeats; check its service.

How agent data flows is in [Agents and central view](SPEC.md#agents-and-central-view-phase-7-after-v1).

### Step 14: See one application across servers

**Do:** in the Log list, under `Pilot · Orders (W3C)`, choose **All servers (2)**. Then open the Explorer for it.

**Expect:**
- The Overview shows the totals of both servers, and each top-list item names each server's part.
- The Explorer has a Server column.
- Clicking the Status header sorts by status code.

**If not:** if a server sits under its own heading (`orders` beside `Orders`), its site name or label differs. Fix it under Agents with **Edit labels** beside the site ([Agents](../README.md#agents)).

## Hand checks to record

These close the checks of F-060, F-076, and F-090 in FEATURES.md, which only a real Windows server can do. Tick each item as you check it, fill in the two lines, and send the section back so the ledger can record it. F-078's check is in [Optional: containerised IIS](#optional-containerised-iis).

### Check F-060: IISight on IIS with Windows sign-in

- [ ] Step 6 ran cleanly on a fresh Windows Server, and a second run with the same parameters reports the app pool, site, and settings file as left as they are.
- [ ] An allowlisted user, through `CONTOSO\IIS Support`, signs in with no prompt and sees the Overview.
- [ ] A domain user who is in neither the allowlist nor the group gets the 403 page naming their identity.

Checked by:
Date:

### Check F-076: agent installer, task, and uninstall

- [ ] `icacls "$env:ProgramFiles\IISight\Agent"` and `icacls "$env:ProgramData\IISight\Agent"` show only SYSTEM, Administrators, and `NT SERVICE\IISightAgent` (read and execute on the first; on the second, create in the folder and modify inside it); `icacls "$env:ProgramData\IISight\AgentConfig"` shows only SYSTEM and Administrators.
- [ ] Event Viewer, Windows Logs, Application, source `IISight Agent`, shows event 1000 at the service's start.
- [ ] A new IIS site's log folder gains Read for `NT SERVICE\IISightAgent` within 15 minutes, or at once with `Start-ScheduledTask -TaskPath '\IISight\' -TaskName 'IISight Agent discovery'`, and the site appears under the agent on the Admin page.
- [ ] `Uninstall-IISightAgent.ps1` (elevated) leaves no `IISightAgent` service, no `IISight Agent discovery` task, none of the three folders, and no `IISight Agent` event source; then revoke the agent under Agents.
- [ ] If the package was signed (`Sign-AgentPackage.ps1`): `Get-AuthenticodeSignature` on each of the seven files it signs shows `Valid`.

Checked by:
Date:

### Check F-090: the agent as a Windows service

- [ ] `Get-CimInstance Win32_Service -Filter "Name='IISightAgent'"` shows `StartName` `NT SERVICE\IISightAgent` and `State` `Running`.
- [ ] `icacls "$env:ProgramData\IISight\Agent\agent.key"` shows exactly three entries: SYSTEM, Administrators, and `NT SERVICE\IISightAgent`.
- [ ] `Stop-Service IISightAgent` finishes cleanly, with no error or start-failure event; `Start-Service IISightAgent` starts it again.
- [ ] With `icacls "$env:ProgramData\IISight\Agent\agent.key" /grant Users:R`, a restart of the service is refused with a start failure (event 3000) saying `agent.key can be read or changed by another account than SYSTEM, Administrators, and the agent's service account.`, never the key itself. Then remove the grant with `icacls "$env:ProgramData\IISight\Agent\agent.key" /remove:g Users` and start the service again.

Checked by:
Date:

## Optional: containerised IIS

Do this only if you have a Windows container host running IIS sites. The agent runs on the host, not in the container ([Agents](../README.md#agents), Containerised IIS).

### Step 15: Mount and name a container's logs

**Do:**
- Copy `Write-IISightSiteManifest.ps1` from `IISight-agent.zip` into the image.
- Start the container with its site's log folder mounted from the host, for example `-v D:\Containers\orders:C:\inetpub\logs\LogFiles\W3SVC1`.
- Have its start script run `Write-IISightSiteManifest.ps1 -Folder 'C:\inetpub\logs\LogFiles\W3SVC1' -Site 'orders' -Name 'Orders API' -App 'Orders' -Env 'Pilot'` before it starts IIS.

**Expect:** `D:\Containers\orders\iisight-site.json` exists on the host, holding those values.

**If not:** the script's message names the bad value. `-Site` is 1 to 49 of `a-z`, `0-9`, and `-`, not `httperr` or `w3svc<digits>`, and must differ between containers on one host.

### Step 16: Point the agent at the host folder

**Do:** run `Install-IISightAgent.ps1` again on the host with the same parameters plus `-ExtraFolders 'D:\Containers\orders'`. It finds the sites at once; later, the `IISight Agent discovery` task does it every 15 minutes, or `Update-IISightAgentSites.ps1` (elevated) at once.

**Expect:** under Agents the host's agent lists `orders`, and the Log list has `<host's machine name> - Orders API` under `Pilot · Orders (W3C)`, beside the other servers.

**If not:** until the manifest is there, the folder is under the agent's skipped sites with the reason. A folder that is a link is never read: it may still be listed under the agent, but no requests arrive from it.

### Check F-078: containerised IIS on Windows

- [ ] A container whose manifest was written by `Write-IISightSiteManifest.ps1` at its start appears under its labels, and its requests show in the Explorer.
- [ ] With `iisight-site.json` replaced by a symbolic link to another file (`New-Item -ItemType SymbolicLink`), the next discovery run lists the folder as skipped with `manifest could not be read`; putting the real file back brings it back.

Checked by:
Date:

## Appendix: the central IISight in a Linux container

Use this instead of steps 5 to 7 if the central IISight runs on a Linux host. People then sign in with local accounts, not Windows sign-in. Agents still need `https://`.

### Step 17: Build and carry in the image

**Do:** outside, build the image with `docker build -f deploy/container/Dockerfile -t registry.internal/iisight:1.0.0 .` from the repository root, leaving out the `--build-arg REGISTRY` that [In a Linux container](../README.md#in-a-linux-container) uses when building inside. Then run `docker save registry.internal/iisight:1.0.0 -o iisight-image.tar`, record its SHA256, and carry the file in. Inside, check the value and run `docker load -i iisight-image.tar`.

**Expect:** `docker image ls` inside lists `registry.internal/iisight:1.0.0`.

**If not:** a checksum that differs means a bad copy; copy it again. Base images must come from your mirror when building inside, but here the image is built outside.

### Step 18: Create the accounts

**Do:**
- For each person, make a password hash with `--hash-password`, reading the password from standard input.
- Put the hashes in `secrets/users.json` beside the compose file (the `deploy/container` folder of the repository, or your copy of it).
- Add the names to the allowlist with `Access__AllowedUsers__0` and the next numbers, and the first Admin with `Access__Admins__0` ([Access](../README.md#access)).

**Expect:** the users file holds only `PBKDF2-SHA256$600000$...` hashes, never a password.

**If not:** a plain-text password or a weak hash stops startup with a message naming the user.

### Step 19: Start it behind a reverse proxy

**Do:**
- In `deploy/container/compose.yaml`, add `Agents__Enabled: "true"` to `environment` (`Storage__DataPath: /data` is already set), point or remove the example log mount, and start it with `docker compose up -d` from `deploy/container`.
- Put a reverse proxy that holds the TLS certificate in front of port 8080, serving `https://iisight.contoso.example/`.

**Expect:** the sign-in page opens over `https://`, an allowlisted account signs in, and `https://iisight.contoso.example/healthz` answers 200.

**If not:** the container's log (`docker compose logs`) names a bad setting. A browser warning means the proxy's certificate is not trusted.

### Step 20: Continue with the agents

**Do:** go on with steps 9 to 14 (agents are already on, so skip step 8), with `-ServerUrl 'https://iisight.contoso.example/'` pointing at the reverse proxy. Behind the proxy, the Admin page shows the proxy's address as each agent's enrollment address, so check the machine name instead, and all agents share one `Agents:EnrollPerMinute` limit (10 a minute by default): enroll at most 10 a minute, or raise it.

**Expect:** the same results as on IIS.

**If not:** a proxy must pass request bodies of at least `Agents:MaxBatchBytes` (4 MiB by default) to `/api/agents/ingest`, or agents get 413 ([Configuration](../README.md#configuration)).

## Not covered yet

- **F-066 (planned):** building the packages inside the closed network on Azure DevOps Server, from the internal feed. Until then, packages come from outside as in steps 1 to 4.
- **F-067 (planned):** a performance run on your reference server.
- **F-062 (planned):** IISight in a Windows container with a gMSA.

How each install fits the rest of IISight is in [Deployment](SPEC.md#deployment).
