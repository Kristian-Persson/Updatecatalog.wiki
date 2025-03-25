 Kör detta kommando i powershell för att skapa ett SHA-256 Code Signing Certifikat:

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