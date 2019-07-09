**Update an existing asset**

This example updates the field `field_10000` with string `'My String'` on asset with ID 1234.
Get asset field identities using Get-SmaAsset on a similar asset if needed.


```powershell
$SetAssetBody = @{
    'Assets' = @(
        @{
            'id'          = 1234
            'field_10000' = 'My String'
        }
    )
}

Set-SmaAsset -Server https://kace.example.com -Org Default -Credential (Get-Credential) -Body $SetAssetBody
```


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