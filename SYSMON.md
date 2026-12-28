
# 🛡️ SYSMON – System Monitor

**Tool Number:** 35  
**Category:** Windows Monitoring & Security  
**Platform:** Windows  
**Developer:** Microsoft Sysinternals

## 📌 About Sysmon

Sysmon (System Monitor) is a Windows system service
and device driver that monitors system activity
and records detailed events in the Windows Event Log.

It is useful for security monitoring, threat detection
and incident investigation.

## ⭐ Features

- Process creation monitoring
- Network connection logging
- File creation monitoring
- Registry activity monitoring
- Process access events
- Security investigation support

## 🔗 Official Resources

- Download:
  https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

- Sysinternals:
  https://learn.microsoft.com/en-us/sysinternals/

## 💻 Installation – Windows

1. Download Sysmon from Microsoft's official website.
2. Extract the downloaded ZIP file.
3. Open PowerShell as Administrator.
4. Go to the extracted Sysmon folder.
5. Install Sysmon:

```powershell
.\Sysmon64.exe -i
```

## 🔍 Check Sysmon

Open Windows Event Viewer.

Navigate to:

Applications and Services Logs
→ Microsoft
→ Windows
→ Sysmon
→ Operational

## 🐉 Kali Linux

Sysmon is designed for Windows.
It does not install natively as a Kali Linux system monitor.

## 📱 Termux

Sysmon is not supported natively on Android Termux.

## ⚠️ Disclaimer

Use Sysmon for authorized system monitoring,
security research and defensive investigation.

**Project:** RK CYBER LAB
