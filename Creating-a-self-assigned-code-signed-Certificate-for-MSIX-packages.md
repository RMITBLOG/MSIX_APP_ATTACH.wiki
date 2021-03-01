Here is an example of creating a Self-assigned code sign certificate. 

`New-SelfSignedCertificate -Type Custom -Subject "CN=RMTIBLOG, O=Ryanmangansitblog, C=GB" -KeyUsage DigitalSignature -FriendlyName "Your friendly name goes here" -CertStoreLocation "cert:\CurrentUser\my" -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}")  `

You can convert to PFX using the following Powershell Script

`$password = ConvertTo-SecureString -String <Your Password> -Force -AsPlainText `
`Export-PfxCertificate -cert "Cert:\CurrentUser\My\<Certificate Thumbprint>" -FilePath <FilePath>.pfx -Password $password`

**Scripts:**
***

[Create Self assigned certificate.](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/Create%20a%20Self-assigned%20Cert/Codesign_self_1_.ps1)

[Convert to PFX script](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/Create%20a%20Self-assigned%20Cert/PFX%20convert.ps1)