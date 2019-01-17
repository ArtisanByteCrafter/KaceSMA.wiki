**New-SmaServiceDeskTicket**

Create a new Service Desk ticket with `New-SmaServiceDeskTicket`. This will submit a new ticket for an SMA user with an ID of 1 into a Service Desk queue with an ID of 1 and a category with an ID of 1234.

> NOTE: IDs can often be found when hovering over a url. For example, hovering over a queue shows `?id=1`, revealing it's queue ID is 1.

```powershell
$NewTicket = @{
    'Tickets' = @(
        @{
            'title'       = "My Title"
            'hd_queue_id' = 1 # ID of desired queue
            'submitter'   = 1 # ID of submitter
            "custom_1"    = 'value to populate custom field 1 with'
            "custom_4"    = 'value to populate custom field 4 with'
            "category"    = 1234 # ID of category to set
        }
    )
}

New-SmaServiceDeskTicket -Server 'https://kace.example.com' -Credential (Get-Credential) -Body $NewTicket
```

**Get-SmaServiceDeskTicket**

Get information about a service desk ticket, with parameter shaping:

````powershell
PS $queryparameters = "?shaping= hd_ticket all,status limited,owner limited,submitter limited,category limited"
PS $t = Get-SmaServiceDeskTicket -Server $testserver -Credential $cred -TicketID 1234 -QueryParameters $queryparameters

PS $t.Tickets

title              : This is my awesome ticket
custom_1           : value of field custom_1
custom_2           :
custom_4           :
custom_3           :
is_manual_due_date : 0
cc_list            :
resolution         : i rock.
created            : 2018-10-01 11:54:36
modified           : 2018-10-01 14:46:41
id                 : 1234
hd_queue_id        : 1
status             : @{id=123; name=Closed; ordinal=7; state=closed}
owner              : @{id=2; user_name=artisanbytecrafter; email=email@example.com; full_name=abc}
submitter          : @{id=1; user_name=submittername; email=submitter@example.com; full_name=submitter}
category           : @{id=1; name=Queue Name::Category Name}
sla_dates          : {}

````
**Set-SmaServiceDeskTicket**

Updates two custom attributes of a ticket with an ID of 1234

````powershell
$Body = @{
    'Tickets' = @(
        @{
            'custom_1' = "text for custom_1"
            'custom_2' = "text for custom_2"
        }
    )
}

Set-SmaServiceDeskTicket -TicketID 1234  -Body $Body -Server https://kace.example.com -Credential (Get-Credential)
````

**Get-SmaServiceDeskQueue**

Retrieve information about categories within a queue whose ID is 1.

```powershell
$queryparameters = "?shaping= categories all"

Get-SmaServiceDeskQueue -Server https://kace.example.com -Credential (Get-Credential) -QueueID 1 -QueryParameters $queryparameters
```