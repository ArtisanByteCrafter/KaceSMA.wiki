**How can i see what fields are available to set on new ticket creation?**

The following endpoint will reveal the fields available to set. It returns objects with a `jsonKey` property you can use in `New-SmaServiceDeskTicket` (below)

> Note: Modify Queue ID and Org parameters as needed.

```powershell
$Params = @{
    Server     = 'https://kace.example.com'
    Org        = 'Default'
    Credential = (Get-Credential)
    QueueID = '1' # Change this to the queue ID you want to submit to
}
$Query = Get-SmaServiceDeskQueueField @Params

$Query.Fields
```

**Create a new ticket**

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

**Get information about a ticket**

Get information about a service desk ticket with ID 1234, with parameter shaping:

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
**Update a ticket's custom fields**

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

**Change a ticket resolution to 'closed on <current date/time>**

```powershell
$Body = @{
    'Tickets' = @(
        @{
            'resolution' = "closed on $(Get-Date)"
        }
    )
}

Set-SmaServiceDeskTicket -TicketID 1234 -Body $Body -Server https://kace.example.com -Credential (Get-Credential)
```

**Update a ticket's status**

Change the status of a ticket with ID 1234. You will need to get the ID of the status you want to change to. You can use `Get-SmaServiceDeskTicket` with query parameters `?shaping=hd_ticket limited,status all` to do this against a ticket already in that state.

````powershell
$Body = @{
    'Tickets' = @(
        @{
            status = 123 # where 123 is the ID of the desired status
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