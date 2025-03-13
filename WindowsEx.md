

## Uninstalls
```markdown
In most cases, if a program appears on the uninstall list in Windows Server 2019, there will be a corresponding registry entry for it. These entries are typically found in the following registry paths:

- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`
- `HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall`
- `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`
- `HKEY_CURRENT_USER\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall`

However, there can be exceptions. For example, some programs might not create a registry entry or might leave behind a phantom entry even after being uninstalled.


```