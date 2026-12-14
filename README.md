# Install and update Sysmon on a Windows Plesk server

Use this runbook on a Windows Server 2019, 2022, or 2025 host. Open **PowerShell as Administrator**.

If Sysmon is already installed and you only need to update its configuration, start at step 2.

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

## 2. Download and apply the configuration

Run this block for both fresh installs and configuration updates. It downloads [ls_plesk_sysmonconfig.xml](https://github.com/libyanspiderllc/plesk_sysmon/blob/main/ls_plesk_sysmonconfig.xml) from the repository’s **main** branch, checks that it is Sysmon XML, and saves it to **C:\Sysmon**. An existing local copy is backed up with a timestamp before replacement. 

The download block sets the local XML’s archive directory to **SysmonArchive** so deleted-file archiving, if enabled, has a separate directory. [Microsoft Sysmon configuration reference](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-configuration-files)

~~~powershell
$installDir = 'C:\Sysmon'
$configPath = Join-Path $installDir 'ls_plesk_sysmonconfig.xml'
$download = @{
    Uri = 'https://raw.githubusercontent.com/libyanspiderllc/plesk_sysmon/main/ls_plesk_sysmonconfig.xml'
}

New-Item -ItemType Directory -Path $installDir -Force -ErrorAction Stop | Out-Null
$stagedPath = Join-Path $installDir ([guid]::NewGuid().ToString('N') + '.xml')

try {
    Invoke-WebRequest @download -UseBasicParsing -ErrorAction Stop -OutFile $stagedPath

    $config = New-Object System.Xml.XmlDocument
    $config.PreserveWhitespace = $true
    $config.Load($stagedPath)
    $archiveDirectory = $config.SelectSingleNode('/Sysmon/ArchiveDirectory')
    if ($config.DocumentElement.Name -ne 'Sysmon' -or $null -eq $archiveDirectory) {
        throw 'The downloaded file is missing the expected Sysmon configuration elements.'
    }
    $archiveDirectory.InnerText = 'SysmonArchive'
    $config.Save($stagedPath)

    if (Test-Path -LiteralPath $configPath -PathType Leaf) {
        $backupPath = "$configPath.$(Get-Date -Format 'yyyyMMdd-HHmmssfff').bak"
        [System.IO.File]::Replace($stagedPath, $configPath, $backupPath)
        Write-Output "Previous configuration saved to $backupPath"
    } else {
        Move-Item -LiteralPath $stagedPath -Destination $configPath -ErrorAction Stop
    }
} finally {
    if (Test-Path -LiteralPath $stagedPath) {
        Remove-Item -LiteralPath $stagedPath
    }
}
~~~

After the download succeeds, run the command for your installation type in the same PowerShell session. For a **new installation**, use the Sysmon executable extracted in step 1. The **-accepteula** switch accepts the Sysinternals license terms. A reboot is unnecessary. [Microsoft installation guidance](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#usage)

~~~powershell
& (Join-Path $installDir 'Sysmon64.exe') -accepteula -i $configPath
~~~

If **Sysmon is already installed**, make sure you have a copy of the currently deployed XML for rollback. The download backs up the XML in **C:\Sysmon**. If you applied the current configuration from another path, save that file too. Use the installed Sysmon executable to apply the downloaded XML. The example below uses the default standalone 64-bit service path. Adjust it if your installation uses a different executable. [Microsoft configuration update guidance](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#examples)

~~~powershell
& "$env:windir\Sysmon64.exe" -c $configPath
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

If you replaced an existing configuration, reapply the saved XML using the same installed executable as in step 2. Replace the example backup path with the path printed by the download command or the backup you saved separately. Verify event ID 16.

~~~powershell
& "$env:windir\Sysmon64.exe" -c 'C:\path\to\previous-config.xml'
~~~

To remove a fresh installation, run the following from elevated PowerShell in **C:\Sysmon**. [Microsoft Sysmon commands](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#examples)

~~~powershell
.\Sysmon64.exe -u
~~~
