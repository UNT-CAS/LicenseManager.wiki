I decided to implement this via a Scheduled Task that we create via a GPP.
In order to make this *just work* on any computer that get's the GPO, we need this to automatically install, update, and run.
Here's the script I came up with to do just that:

```powershell
$lm = 'LicenseManager'
$lmm = Get-Module $lm -ListAvailable
if (-not $lmm) {
    Install-PackageProvider -Name 'NuGet' -MinimumVersion '2.8.5.201' -Force
    Install-Module $lm -Force
} elseif ($lmm.Version -ne (Find-Module $lm).Version) {
    Update-Module $lm -Force
    $lmm = Get-Module $lm -ListAvailable
    $max = ($lmm | Measure-Object -Property 'Version' -Maximum).Maximum
    $lmm | Where-Object { $_.Version -ne $max } | ForEach-Object { Uninstall-Module -Name $_.Name -RequiredVersion $_.Version -Force }
}
Import-Module $lm -Force
Invoke-LicenseManager
```
