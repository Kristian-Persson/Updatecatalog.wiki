### Now, let's automate the download, packaging, and catalog update whenever a new version is released.
### This guide is made with google crome as example.
***

## 1️⃣ Automatically Download the Latest Chrome MSI
Use PowerShell to check for updates and download new versions:
```powershell 
# Define download URL and destination path

$ChromeDownloadUrl = "https://dl.google.com/tag/s/dl/chrome/install/googlechromestandaloneenterprise64.msi"
$DestinationPath = "C:\UpdateCatalog\GoogleChrome\chrome.msi"

# Download latest Chrome MSI

Invoke-WebRequest -Uri $ChromeDownloadUrl -OutFile $DestinationPath
```
## 2️⃣ Package the MSI into a New .CAB File
```powershell 
$DDFContent = @"
.Set CabinetNameTemplate=ChromeUpdate.cab
.Set DiskDirectory1=C:\UpdateCatalog\GoogleChrome
"C:\UpdateCatalog\GoogleChrome\chrome.msi"
"@
$DDFFile = "C:\UpdateCatalog\GoogleChrome\chrome.ddf"
$DDFContent | Out-File -Encoding ascii -FilePath $DDFFile
Start-Process -FilePath "makecab.exe" -ArgumentList "/F $DDFFile" -Wait
```
## 3️⃣ Update the Catalog XML Automatically
Modify the existing UpdatesCatalog.xml file to reflect the new version:

```powershell 
# Define the catalog file path
$CatalogFile = "C:\UpdateCatalog\UpdatesCatalog.xml"

# Get the new MSI version
$NewVersion = (Get-Item "C:\UpdateCatalog\GoogleChrome\chrome.msi").VersionInfo.FileVersion

# Read the current XML
[xml]$Catalog = Get-Content $CatalogFile

# Update the version info
$Catalog.Updates.Update.Title = "Google Chrome Enterprise v$NewVersion"
$Catalog.Updates.Update.DownloadUrl = "https://yourcompany.com/updates/GoogleChromeUpdate.cab"
$Catalog.Updates.Update.SHA256 = (Get-FileHash -Algorithm SHA256 "C:\UpdateCatalog\GoogleChrome\ChromeUpdate.cab").Hash

# Save the modified XML
$Catalog.Save($CatalogFile)
```
## 4️⃣ Digitally Sign the Catalog (.CAB)
SCCM requires signed catalogs for security reasons.

```powershell 
$CertName = "YourCompany Code Signing Cert"
$CABFile = "C:\UpdateCatalog\GoogleChrome\ChromeUpdate.cab"
SignTool sign /v /s MY /n $CertName /fd SHA256 /t http://timestamp.digicert.com $CABFile