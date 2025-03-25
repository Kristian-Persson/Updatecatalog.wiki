1️⃣  Create an Update Package (Google Chrome MSI Example)  
Download the Google Chrome Enterprise MSI from:  
https://dl.google.com/tag/s/dl/chrome/install/googlechromestandaloneenterprise64.msi

2️⃣  Place it in a structured folder like:  
```Bash
C:\UpdateCatalog\GoogleChrome\Version_123\
```
3️⃣  Use Microsoft's MakeCab Tool to package it:  
```Bash
makecab /F C:\UpdateCatalog\GoogleChrome\chrome.ddf
```

4️⃣  Where chrome.ddf contains:  
```Bash
.Set CabinetNameTemplate=ChromeUpdate.cab  
.Set DiskDirectory1=C:\UpdateCatalog\GoogleChrome  
.Set MaxDiskSize=1000000000  
.Set CompressionType=MSZIP  
.Set Cabinet=on  
.Set Compress=on  
C:\UpdateCatalog\GoogleChrome\Version_123\chrome.msi  
```
➡️ What this does:  

MaxDiskSize=1000000000 → Prevents excessive fragmentation.  
CompressionType=MSZIP → Faster than default LZX compression.  
Cabinet=on & Compress=on → Ensures proper compression.  

Now you have ChromeUpdate.cab that can be part of your catalog.
