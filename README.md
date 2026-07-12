# KaiConnect Caller ID Portable Diagnostic

Bu paket final Caller ID ürünü veya KaiConnect installer'ı değildir. Müşteri bilgisayarındaki modem uyumluluğunu, mevcut KaiConnect kurulumunu değiştirmeden doğrulamak için hazırlanmış geçici saha aracıdır.

## Güvenlik sınırı

- Paket Windows Service kurmaz, güncellemez veya kaldırmaz.
- Mevcut KaiConnect klasörünün üzerine açılmaz.
- Bu pre-release saha paketi code-sign edilmemiştir; yalnız manifest SHA-256 doğrulamasından sonra yetkili operatör tarafından kullanılır ve production installer olarak dağıtılmaz.
- İlk adımda yalnız `caller-id list` çalıştırılır; bu komut COM portu açmaz ve AT komutu göndermez.
- `KaiConnect-Caller-ID-Discovery.cmd` yalnız read-only cihaz keşfi komutunu çalıştıran güvenli kısayoldur; probe başlatamaz.
- `caller-id probe`, yalnız geliştirme ekibi güvenli listeden tekil hedef portu doğruladıktan sonra çalıştırılır.
- EXE çift tıklanmaz ve argümansız çalıştırılmaz.
- Telefon numarası, raw modem çıktısı, raw PnP kimliği veya USB seri numarası notlara ve ticket metnine yazılmaz.

## 1. Paketi doğrulama ve açma

ZIP, `manifest.json` ve bu README aynı teslim klasöründe bulunmalıdır. ZIP dosyasının SHA-256 değeri manifest ile doğrulanmadan EXE çalıştırılmaz.

```powershell
$PackageDirectory = "C:\Users\Public\Downloads\KaiConnect-CallerId-Diagnostic-Package"
$ManifestPath = Join-Path $PackageDirectory "manifest.json"
$Manifest = Get-Content -LiteralPath $ManifestPath -Raw -Encoding utf8 | ConvertFrom-Json
$ZipPath = Join-Path $PackageDirectory $Manifest.zip.fileName
$ExpectedSha256 = $Manifest.zip.sha256
$ActualSha256 = (Get-FileHash -LiteralPath $ZipPath -Algorithm SHA256).Hash

if (-not $ActualSha256.Equals(
    $ExpectedSha256,
    [StringComparison]::OrdinalIgnoreCase)) {
  throw "Diagnostic ZIP SHA-256 doğrulaması başarısız."
}

$DiagnosticRoot = "C:\KaiConnect-CallerId-Diagnostic"
if (Test-Path -LiteralPath $DiagnosticRoot) {
  throw "Diagnostic klasörü zaten var. Önce önceki saha çalışmasının sahibini doğrulayın."
}

Expand-Archive -LiteralPath $ZipPath -DestinationPath $DiagnosticRoot
$KaiConnectExe = Join-Path $DiagnosticRoot "KaiConnect.Service.exe"

if (-not (Test-Path -LiteralPath $KaiConnectExe -PathType Leaf)) {
  throw "Diagnostic EXE bulunamadı."
}
```

## 2. İlk ve salt-okunur adım

En kolay yöntem: çıkarılan klasördeki `KaiConnect-Caller-ID-Discovery.cmd` dosyasına sağ tıklayıp **Yönetici olarak çalıştırın**. Açılan penceredeki JSON çıktısını geliştirme ekibine iletin ve orada durun.

Aynı işlemin PowerShell karşılığı:

Yönetici PowerShell'de:

```powershell
& $KaiConnectExe caller-id list
$ListExitCode = $LASTEXITCODE
$ListExitCode
```

Beklenen çıkış kodu `0` değeridir. JSON çıktısını geliştirme ekibine iletin ve bu noktada durun. Cihaz görünmeden veya hedef port tekil biçimde doğrulanmadan probe çalıştırmayın.

## 3. Probe aşaması

Geliştirme ekibi listede görünen hedef portu doğruladıktan sonra paket içindeki `FIELD-GUIDE.md` dosyasının interaktif probe, LocalSystem, normal/private çağrı, replug/restart ve port-meşgul adımlarını uygulayın.

Her probe için benzersiz rapor yolu kullanılır. Üretilen JSON raporu metin içine kopyalamayın; dosyayı SHA-256 değeriyle birlikte teslim edin.

## 4. Temizlik

Saha kanıtları güvenli teslim konumuna alındıktan ve çalışan proses kalmadığı doğrulandıktan sonra yalnız portable klasörü silinir. Kurulu KaiConnect klasörüne dokunulmaz.

```powershell
$ResolvedDiagnosticRoot = (Resolve-Path -LiteralPath $DiagnosticRoot).Path
$ExpectedDiagnosticRoot = [IO.Path]::GetFullPath("C:\KaiConnect-CallerId-Diagnostic")
if (-not $ResolvedDiagnosticRoot.Equals(
    $ExpectedDiagnosticRoot,
    [StringComparison]::OrdinalIgnoreCase)) {
  throw "Beklenmeyen diagnostic klasörü; temizlik reddedildi."
}

$PortableProcesses = @(Get-CimInstance Win32_Process -Filter "Name='KaiConnect.Service.exe'" |
  Where-Object {
    $_.ExecutablePath -and
    $_.ExecutablePath.StartsWith(
      $ResolvedDiagnosticRoot + [IO.Path]::DirectorySeparatorChar,
      [StringComparison]::OrdinalIgnoreCase)
  })

if ($PortableProcesses.Count -gt 0) {
  throw "Portable diagnostic prosesi hâlâ çalışıyor; klasör silinmedi."
}

Remove-Item -LiteralPath $DiagnosticRoot -Recurse -Force
```
