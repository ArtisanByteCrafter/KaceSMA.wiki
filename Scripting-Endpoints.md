
**New-SmaScriptTask**

Add a new task to an existing script. See following table for a list of (some) task IDs. 

````powershell
$taskparams = @{
    'attempts' = 2
    'onFailure' = 'break'
    'onRemediationFailure' = @(
        @{
            'id'= 27
            'params'= [ordered]@{
                'type'='status'
                'message'='test remediation message2'
            }
        }
    )
}
New-SmaScriptTask -Server https://kace.example.com -Org Default -Credential (Get-Credential) -ScriptID 1234 -Body $taskparams
````

This is a table of Task IDs

| Task Name            | Task ID | Parameters   |
|----------------------|---------|--------------|
| Verify a path exists | 6       | path         |
| Log a message        | 27      | type,message |
|                      |         |              |

**Invoke-SmaScript**

Run a script against an array of machines

````powershell
Invoke-SmaScript -Server 'https://kace.example.com' -Credential (Get-Credential) -ScriptID 1234 -TargetMachineIDs 5678,2345,4567
````

**Duplicate a Script**

This example uses `Get-SmaScript` to retrieve the attributes of an existing script, removes the ID and name fields, then creates a new script with a new name that is a copy of the source script.

````powershell
$OldScript = <ID_of_script_to_duplicate_here>
$NewScriptName = "Copy-MyNewScriptName"

$ToDuplicate = Get-SmaScript -Server https://kace.example.com -Credential (Get-Credential) -ScriptID $OldScript
$ToDuplicate.psobject.properties.remove('id')
$ToDuplicate.psobject.properties.remove('name')
$ToDuplicate | Add-Member -NotePropertyName 'name' -NotePropertyValue $NewScriptName
$hashtable = @{}
foreach( $property in $ToDuplicate.psobject.properties.name )
{
    $hashtable[$property] = $ToDuplicate.$property
}

$NewScript = @{
    'Scripts' =@(
        $hashtable
    )
}

New-SmaScript -Server $server -Credential $credentials -Body $NewScript
````
