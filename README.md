# Microsoft Store Apps Update Remediation

This project contains Microsoft Intune remediation scripts for detecting whether Microsoft Store apps have completed an update scan and triggering a Store apps update scan when remediation is needed.

## Files

- `Detection_Script.ps1` checks the Store apps update scan status by querying the `MDM_EnterpriseModernAppManagement_AppManagement01` CIM class.
- `Remediation_Script.ps1` triggers a Microsoft Store apps update scan by invoking the `UpdateScanMethod` CIM method.

## How It Works

The detection script queries:

```powershell
Root\cimv2\mdm\dmmap:MDM_EnterpriseModernAppManagement_AppManagement01
```

It evaluates the `LastScanError` value:

- `0` means Store apps are considered updated.
- Any non-zero value means remediation should run.
- Query failures return a custom failure exit code.

When remediation runs, the remediation script invokes `UpdateScanMethod` on the same CIM object to trigger a Microsoft Store apps update scan.

## Exit Codes

### Detection Script

| Exit Code | Meaning |
| --- | --- |
| `0` | Store apps are updated. |
| `1` | Store apps are not updated, so remediation should run. |
| `2000` | Detection could not query the required CIM object or hit an exception. |

### Remediation Script

| Exit Code | Meaning |
| --- | --- |
| `0` | Store apps update scan was triggered successfully. |
| `2000` | Remediation failed because the CIM object could not be queried or an exception occurred. |

## Logging

Both scripts write logs to:

```text
C:\ProgramData\IntuneRemediations\StoreApps
```

Log files are timestamped:

- `Detection-yyyyMMdd-HHmmss.log`
- `Remediation-yyyyMMdd-HHmmss.log`

Each log entry is also written to standard output so it can appear in Intune remediation logs.

## Intune Deployment

Use these scripts with an Intune remediation package:

1. Go to the Microsoft Intune admin center.
2. Navigate to **Devices** > **Remediations**.
3. Create a new remediation script package.
4. Upload `Detection_Script.ps1` as the detection script.
5. Upload `Remediation_Script.ps1` as the remediation script.
6. Configure assignment and schedule settings for the target device group.

Recommended script settings:

- Run script in 64-bit PowerShell: **Yes**
- Run this script using the logged-on credentials: **No**
- Enforce script signature check: choose based on your tenant policy

## Requirements

- Windows devices managed by Microsoft Intune.
- Access to the `Root\cimv2\mdm\dmmap` CIM namespace.
- Permissions to write logs under `C:\ProgramData\IntuneRemediations\StoreApps`.

## Troubleshooting

If detection or remediation returns `2000`, check the generated log file for the exception message. Common causes include the required CIM object not being available, MDM policy not being fully applied, or the script running in an unexpected context.
