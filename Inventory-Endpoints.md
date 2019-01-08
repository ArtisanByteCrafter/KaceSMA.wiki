Inventory Examples:
---

**Return Machines with Encryption status of "Fully Encrypted"**

```powershell
Get-SmaMachineInventory -Server https://kace.example.com -Org Default -Credential (Get-Credential) -QueryParameters "?shaping=machine limited&filtering=machine_bitlocker_volume.conversion_status eq fully encrypted"
```
> TIP: You can display a nice table of the resulting computers/status by saving the query above to a variable* `$encrypted`, *then*:

```powershell
$encrypted.Machines | %{[pscustomobject]@{'Computer'=($_.Name);'Conversion Status'='Fully Encrypted'}}
```

**Return SMA inventory machines with title 'Arduino' installed:**

```powershell
Get-SmaMachineInventory -Server https://kace.example.com -Org Default -QueryParameters "?filtering=software.name eq arduino" -Credential (Get-Credential)
```


**Return all inventory members of smart label named `D - SmartLabel - Test`**

````powershell
Get-SmaMachineInventory -Server https://kace.example.com -Org Default -Credential (Get-Credential) -QueryParameters "?shaping=machine all&paging=limit ALL&filtering=label.name eq D - SmartLabel - Test"
````


**Find the registry uninstall strings of all Software Inventory VMWare products**

```powershell
$result = Get-SmaSoftwareInventory -Server https://kace.example.com -Org Default -Credential (Get-Credential) -QueryParameters "?paging=limit ALL&shaping=software ALL&filtering=software.name co vmware"

$result.Software | Select Name,Display_Version,Uninstall_String
```
