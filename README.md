# Day-3-Analyze-Windows-Powershell-Logs

**Project Overview**

Performed a basic Windows SOC lab to simulate PowerShell command execution and monitor the activity using Windows Event Logging.

Enabled PowerShell Module Logging through Group Policy, executed a PowerShell command to open the Windows hosts file using Notepad, and verified the generated Event ID 4103 in Windows Event Viewer.

**Lab Architecture**

Operating System: Windows

Command Execution: Windows PowerShell

Logging: PowerShell Module Logging

Monitoring: Windows Event Viewer

**Implementation**

Enabled PowerShell Module Logging through Local Group Policy Editor. Executed a PowerShell command to open the Windows hosts file using Notepad. Opened Windows Event Viewer and navigated to PowerShell Operational Logs. Identified Event ID 4103 and verified the PowerShell module execution details.

**PowerShell Command**

Start-Process "notepad.exe" "C:\Windows\system32\drivers\etc\hosts"

**Event Monitoring**

PowerShell Module Logging (Event ID 4103)

Verified the PowerShell module execution details in Windows Event Viewer.

**Skills Demonstrated**

Windows Event Logging | PowerShell Monitoring | Group Policy Configuration | Event ID Analysis | Basic SOC Investigation

**Screenshots**

Add screenshots of Module Logging configuration, PowerShell command execution, and Event ID 4103 in Windows Event Viewer here.

**Tools Used**

Windows PowerShell | Group Policy Editor | Windows Event Viewer | VMware

<img width="810" height="582" alt="image" src="https://github.com/user-attachments/assets/4927d5af-e8d4-4716-97ab-95b9f7fe3bb0" />
<img width="778" height="571" alt="image" src="https://github.com/user-attachments/assets/6dcc0cab-dc05-46cf-9c33-e00e97036a40" />

