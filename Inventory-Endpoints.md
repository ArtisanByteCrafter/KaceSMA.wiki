Inventory Examples:
---

**Return all software on all machines**

This will return machine objects with a Software property that includes all software installed on them.

```powersshell
$InvokeParams = @{
    Server = 'https://kace.example.com'
    Org = 'Default'
    Credential = (Get-Credential)
    QueryParameters = "?shaping=machine limited,software limited"
}

$Query = Get-SmaMachineInventory @InvokeParams

$Results = Foreach ($Computer in $Query.Machines) {
    [PSCustomObject]@{
        ComputerName = $Computer.Name
        KaceID = $Computer.ID
        Software =($Computer.Software.Display_name) -join ','
    }
}

$Results

```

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

**Update a machine's notes field.**

This example puts the current date/time into the notes field for a machine with ID 1234.

```powershell
$Body = @{
    'Machines' = @(
        @{
            'id' = 1234
            'notes' = ((Get-Date).tostring())

        }
    )
}

Set-SmaMachineInventory -Server 'https://kace.example.com' -Credential (Get-Credential) -Body $Body -MachineID 1234
```
