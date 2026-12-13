# Install Sysmon on a Windows Plesk server

Use this runbook on a Windows Server 2019, 2022, or 2025 pilot host. Open **PowerShell as Administrator**.

## 1. Download and extract Sysmon

Download the official Sysinternals ZIP to your Windows profile’s **Downloads** folder and extract it to **C:\Sysmon**. If Downloads is redirected, set the first line to the actual folder path. [Microsoft Sysinternals download page](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

**C:\Sysmon** is also the default deleted-file archive path. If an existing installation already uses it as an archive, preserve the archive and its permissions. Resolve the archive location before using that path for installation files. [Microsoft Sysmon archive documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#event-id-23-filedelete-file-delete-archived)

~~~powershell
$downloads = Join-Path $env:USERPROFILE 'Downloads'
$zipPath = Join-Path $downloads 'Sysmon.zip'
$installDir = 'C:\Sysmon'

New-Item -ItemType Directory -Path $downloads -Force -ErrorAction Stop | Out-Null
Invoke-WebRequest -UseBasicParsing -ErrorAction Stop -OutFile $zipPath -Uri 'https://download.sysinternals.com/files/Sysmon.zip'
Expand-Archive -LiteralPath $zipPath -DestinationPath $installDir -ErrorAction Stop
Set-Location $installDir
~~~

Verify that the signature status is **Valid** and the publisher is Microsoft. Check that the binary supports configuration schema version **4.91**. [Microsoft Sysmon commands](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#examples)

~~~powershell
Get-AuthenticodeSignature .\Sysmon64.exe |
    Select-Object Status, @{Name='Publisher'; Expression={$_.SignerCertificate.Subject}}

.\Sysmon64.exe -s
~~~

## 2. Prepare the pilot XML and install Sysmon

Copy [ls_plesk_sysmonconfig.pilot.xml](ls_plesk_sysmonconfig.pilot.xml) to **C:\Sysmon**. In the server copy, replace the existing archive directory entry with the line below. This reserves a separate directory at the root of each volume if deleted-file archiving is enabled later. [Microsoft Sysmon configuration reference](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-configuration-files)

~~~xml
<ArchiveDirectory>SysmonArchive</ArchiveDirectory>
~~~

For a **new installation**, run the following from **C:\Sysmon**. The **-accepteula** switch accepts the Sysinternals license terms. A reboot is unnecessary. [Microsoft installation guidance](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#usage)

~~~powershell
.\Sysmon64.exe -accepteula -i .\ls_plesk_sysmonconfig.pilot.xml
~~~

If **Sysmon is already installed**, save a copy of the currently deployed XML for rollback, then apply the pilot configuration.

~~~powershell
.\Sysmon64.exe -c .\ls_plesk_sysmonconfig.pilot.xml
~~~

## 3. Verify local logging

Run a harmless command and look for **event ID 1** with **Sysmon-Plesk-Smoke-Test** in the command line. After updating an existing installation, look for **event ID 16**, which records the configuration change. [Microsoft Sysmon event reference](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#events)

~~~powershell
cmd.exe /d /c "echo Sysmon-Plesk-Smoke-Test"

Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-Sysmon/Operational'
    Id        = 1, 16
    StartTime = (Get-Date).AddMinutes(-5)
} -MaxEvents 30 | Format-List TimeCreated, Id, Message
~~~

## 4. Confirm Wazuh collection

Check whether the agent already collects **Microsoft-Windows-Sysmon/Operational** through local or centralized configuration. If the channel is missing and the agent is configured locally, add this block inside the **ossec_config** element in **C:\Program Files (x86)\ossec-agent\ossec.conf**. After saving, run **Restart-Service -Name Wazuh** in elevated PowerShell. [Wazuh Sysmon collection guidance](https://documentation.wazuh.com/current/user-manual/manager/event-logging.html)

~~~xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
~~~

Rerun the smoke test and look for the event under the correct agent in Wazuh. Check archived events if archiving is enabled. The alerts view shows events that meet the configured alert threshold.

## Rollback

If the pilot replaced an existing configuration, run the following from **C:\Sysmon**, using the path to the saved XML. Verify event ID 16.

~~~powershell
.\Sysmon64.exe -c "C:\path\to\previous-config.xml"
~~~

To remove a fresh pilot installation, run the following from elevated PowerShell in **C:\Sysmon**. [Microsoft Sysmon commands](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#examples)

~~~powershell
.\Sysmon64.exe -u
~~~
