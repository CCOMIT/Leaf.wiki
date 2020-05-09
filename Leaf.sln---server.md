* Located in "C:\Git\Leaf\src\server\Leaf.sln"
* It requires .NET Core 2.2, which I had to download: https://dotnet.microsoft.com/download/dotnet-core/2.2
* I had to create JWT tokens per https://github.com/uwrit/leaf/blob/master/docs/deploy/app/README.md#creating-a-jwt-signing-key
  * From GitBash:
    * `cd ~/documents`
    * `openssl req -nodes -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 3650 -subj "/CN=urn:leaf:issuer:leaf.uiowa.edu"`
    * `openssl pkcs12 -in cert.pem -inkey key.pem -export -out leaf.pfx -password pass:CCOMIT`
  * Then I moved the three generated files from Documents to a new jwt folder in the solution folder
* appsettings.json
  * I don't have a REDCap token, so I set Export/REDCap/Enabled and Import/REDCap/Enabled to false