I decided to implement this via a Scheduled Task that we create via a GPP.
In order to make this *just work* on any computer that get's the GPO, we need this to automatically install, update, and run.
Here's the script I came up with to do just that:

```powershell
$lm = 'LicenseManager'
$lmm = Get-Module $lm -ListAvailable
$flm = Find-Module $lm
if (-not $lmm) {
    Install-PackageProvider -Name 'NuGet' -MinimumVersion '2.8.5.201' -Force
    Install-Module $lm -Force
} elseif ($lmm.Version -ne $flm.Version) {
    Update-Module $lm -Force
    Get-Module $lm -ListAvailable | Where-Object { $_.Version -ne $flm.Version } | ForEach-Object { Uninstall-Module -Name $_.Name -RequiredVersion $_.Version -Force }
}
Import-Module $lm -Force
Invoke-LicenseManager
```

Of course, we need to turn that into a suitable command for use in a run command.
So we make it a one-liner and call it like so:

```cmd
powershell.exe -W H -Ex Bypass -NoP -NonI "$lm = 'LicenseManager'; $lmm = Get-Module $lm -ListAvailable; $flm = Find-Module $lm; if (-not $lmm) { Install-PackageProvider -Name 'NuGet' -MinimumVersion '2.8.5.201' -Force; Install-Module $lm -Force; } elseif ($lmm.Version -ne $flm.Version) { Update-Module $lm -Force; Get-Module $lm -ListAvailable | Where-Object { $_.Version -ne $flm.Version } | ForEach-Object { Uninstall-Module -Name $_.Name -RequiredVersion $_.Version -Force }; }; Import-Module $lm -Force; Invoke-LicenseManager"
```
