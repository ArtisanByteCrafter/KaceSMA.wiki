**Archive an Asset**
This example archives an asset with ID 1234

```powershell
$Body = @{
    archiveReason = "Testing Archival via API"
}
Set-SmaAssetAsArchived -Server https://kace.example.com -Org Default -Credential (Get-Credential) -AssetID 1234 -Body $Body
```