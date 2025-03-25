Manually create an XML file that SCCM can read:

```xml
<?xml version="1.0" encoding="utf-8"?>
<UpdatesCatalog>
  <Publisher>YourCompany</Publisher>
  <DisplayName>My Custom Update Catalog</DisplayName>
  <Description>Catalog for third-party app updates.</Description>
  <SupportUrl>https://yourcompany.com/support</SupportUrl>
  <MoreInfoUrl>https://yourcompany.com/moreinfo</MoreInfoUrl>
  <Updates>
    <Update>
      <Title>Google Chrome Enterprise</Title>
      <Description>Latest Google Chrome MSI.</Description>
      <DownloadUrl>https://yourcompany.com/updates/GoogleChromeUpdate.cab</DownloadUrl>
      <SHA256>1234567890abcdef...</SHA256>
    </Update>
  </Updates>
</UpdatesCatalog>
