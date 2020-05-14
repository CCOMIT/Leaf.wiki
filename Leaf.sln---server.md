The .sln is for the api, not the UI.

* Located in "C:\Git\Leaf\src\server\Leaf.sln"
* It requires .NET Core 2.2, which I had to download: https://dotnet.microsoft.com/download/dotnet-core/2.2
* I had to create JWT tokens per https://github.com/uwrit/leaf/blob/master/docs/deploy/app/README.md#creating-a-jwt-signing-key
  * From GitBash:
    * `cd ~/documents`
    * `openssl req -nodes -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 3650 -subj "/CN=urn:leaf:issuer:leaf.uiowa.edu"`
    * `openssl pkcs12 -in cert.pem -inkey key.pem -export -out leaf.pfx -password pass:CCOMIT`
  * Then I moved the three generated files from Documents to a new jwt folder in the solution folder
* **appsettings.json**
  * https://github.com/uwrit/leaf/blob/master/docs/deploy/app/README.md#configuring-the-appsettingsjson-file
  * Set Jwt/Issuer to `urn:leaf:issuer:leaf.uiowa.edu`
  * I don't have a REDCap token, so I set Export/REDCap/Enabled and Import/REDCap/Enabled to `false`
  * Changed `Compiler` settings to match the i2b2 template provided in the readme linked above.  Only difference is that our i2b2 uses i2b2 as the schema name rather than dbo.
```JSON
  "Compiler": {
    "Alias": "@",
    "SetPerson": "I2B2.PATIENT_DIMENSION",
    "SetEncounter": "I2B2.VISIT_DIMENSION",
    "FieldPersonId": "PATIENT_NUM",
    "FieldEncounterId": "ENCOUNTER_NUM",
    "FieldEncounterAdmitDate": "START_DATE",
    "FieldEncounterDischargeDate": "END_DATE"
  },
```
* **Program.cs**
  * Added this logic to create the required environment vars:
```C#
#if DEBUG
        private static void SetEnvironmentVars()
        {
            var apiRoot = @"C:\Git\Leaf\src\server\API";
            SetEnvironmentVar(Config.Logging.Directory, Path.Combine(apiRoot, "Logs"));
            SetEnvironmentVar("LEAF_JWT_CERT", @"C:\Git\Leaf\src\server\jwt\cert.pem");
            SetEnvironmentVar("LEAF_JWT_KEY", @"C:\Git\Leaf\src\server\jwt\leaf.pfx");
            SetEnvironmentVar("LEAF_JWT_KEY_PW", @"CCOMIT");
            SetEnvironmentVar("LEAF_APP_DB", @"Data Source=HC-ICTSSQLSBS1;Initial Catalog=Leaf;Integrated Security=SSPI;");
            SetEnvironmentVar("LEAF_CLIN_DB", @"Data Source=HC-ICTSSQLSBS1;Initial Catalog=I2B2Build;Integrated Security=SSPI;");
        }

        private static void SetEnvironmentVar(string varName, string valueIfMissing, bool force = true)
        {
            if (force || (Environment.GetEnvironmentVariable(varName) == null))
                Environment.SetEnvironmentVariable(varName, valueIfMissing);
        }
#endif
```
* **launchSettings.json **
  * I changed the two `applicationUrl` values to `http://localhost:5001/` but I don't think that was necessary.
