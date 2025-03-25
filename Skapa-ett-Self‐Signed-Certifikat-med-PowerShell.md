## Steg 1: Kör detta kommando i powershell för att skapa ett SHA-256 Code Signing Certifikat.  

```powershell
$cert = New-SelfSignedCertificate `
  -Subject "CN=MyCompany Code Signing" `
  -Type CodeSigningCert `
  -CertStoreLocation "Cert:\LocalMachine\My" `
  -KeyUsage DigitalSignature `
  -HashAlgorithm SHA256 `
  -NotAfter (Get-Date).AddYears(5)
```
➡️ Vad detta gör:  
✅ Skapar ett certifikat för kodsignering  
✅ Lägger det i LocalMachine Store  
✅ Giltigt i 5 år  
✅ Använder SHA-256, vilket krävs för SCCM  
  
## Steg 2: Exportera Certifikatet för Användning

### Exportera till en PFX-fil (privat nyckel ingår)
```powershell

$CertThumbprint = (Get-ChildItem Cert:\LocalMachine\My | Where-Object {$_.Subject -match "MyCompany Code Signing"}).Thumbprint
Export-PfxCertificate -Cert "Cert:\LocalMachine\My\$CertThumbprint" -FilePath "C:\Certs\MyCodeSignCert.pfx" -Password (ConvertTo-SecureString -String "MyStrongPassword123" -Force -AsPlainText)
```
📌 Spara lösenordet på en säker plats (t.ex. en lösenordshanterare).  

## Steg 3: Installera Certifikatet för Signering
### SCCM och Windows måste lita på certifikatet.

### Importera certifikatet till Trusted Root & Trusted Publishers

```powershell

Import-PfxCertificate -FilePath "C:\Certs\MyCodeSignCert.pfx" `
  -CertStoreLocation Cert:\LocalMachine\Root `
  -Password (ConvertTo-SecureString -String "MyStrongPassword123" -Force -AsPlainText)

Import-PfxCertificate -FilePath "C:\Certs\MyCodeSignCert.pfx" `
  -CertStoreLocation Cert:\LocalMachine\TrustedPublisher `
  -Password (ConvertTo-SecureString -String "MyStrongPassword123" -Force -AsPlainText)
```
➡️ Nu litar Windows på ditt certifikat!  
  
## Steg 4: Signera Update Catalog (.CAB-filen)

### Kör detta kommando för att signera filen:

```Bash
cmd
signtool sign /v /fd SHA256 /f C:\Certs\MyCodeSignCert.pfx /p MyStrongPassword123 /t http://timestamp.digicert.com C:\UpdateCatalog\GoogleChromeUpdate.cab
```
➡️ Förklaring av parametrarna:  
/fd SHA256 → Använder SHA-256 signatur  
/f C:\Certs\MyCodeSignCert.pfx → Använder certifikatet  
/p MyStrongPassword123 → Lösenord för PFX-filen  
/t http://timestamp.digicert.com → Timestamp så att signaturen är giltig även efter certifikatets utgångsdatum  

2️⃣ Verifiera signeringen:
```Bash
cmd
signtool verify /pa /v C:\UpdateCatalog\GoogleChromeUpdate.cab
```
✅ Om allt gick rätt ser du "Successfully verified".  
## Steg 5: Förvara Certifikatet på ett Säkert Sätt
### Eftersom PFX-filen innehåller din privata nyckel, är det extremt viktigt att lagra den på rätt sätt.

Säkra sätt att förvara certifikatet
Lagra det på en säker plats, t.ex.

En krypterad USB-sticka

Ett säkerhetsvault (t.ex. Bitwarden, KeePass)

Använd en certifikattjänst som Azure Key Vault eller AWS KMS

Undvik att lägga PFX-filen på servrar som används av andra  
  
##  Sammanfattning
✅ Skapa ett self-signed certifikat om du bara ska använda det internt.  
✅ Exportera & installera certifikatet så att SCCM litar på det.  
✅ Signera ditt update catalog (.cab) med signtool.  
✅ Förvara PFX-filen säkert i ett vault eller en krypterad enhet.  
✅ Om andra företag ska lita på ditt certifikat, köp ett från DigiCert eller GlobalSign.  

Vill du ha hjälp att sätta upp en certifikatserver (PKI) för att hantera signeringar internt? 