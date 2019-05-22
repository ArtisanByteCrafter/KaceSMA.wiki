**Archive an Asset**

This example archives an asset with ID 1234

```powershell
$Body = @{
    archiveReason = "Testing Archival via API"
}

$ArchiveSplat = @{
    Server = 'https://kace.example.com'
    Org = Default
    Credential = (Get-Credential)
    AssetId = 1234
    Body = $Body
}
Set-SmaAssetAsArchived @ArchiveSplat
```