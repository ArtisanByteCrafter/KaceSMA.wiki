**Get-SmaReportingDefinition**

Retrieve reporting information about a specific report (ID 1234), including the SQL query itself.

> NOTE: You will need to include the OrgID as a query parameter.

```powershell
Get-SmaReportingDefinition -Server https://kace.example.com -Credential (Get-Credential) -DefinitionID 1234 -QueryParameters "?orgID=1"
```