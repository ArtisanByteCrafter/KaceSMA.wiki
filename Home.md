General Information
---
The `-QueryParameters` Parameter is used when appending filters,sorting,paging limits and more to a GET method API call. When used effectively, these can be a powerful way to return only the data you want.

> **As a best practice**, *consider the type of information you want to receive and include it as a shaping parameter. If all you need is a computer name and/or ID, include the query parameter* `?shaping=machine limited`. *You can still filter on additional criteria, but performance is improved by not retrieving useless fields.*

Frequently Asked Questions
---
Visit our [FAQ page](https://github.com/ArtisanByteCrafter/KaceSMA/wiki/FAQ) for common questions and tips.

Help Docs
---
Located in the `/docs` folder 😄  

Query Parameter Examples
---

**Get-SmaMachineInventory**

_get machines that have fully encrypted bitlocker volumes:_

```
"?shaping=machine limited&filtering=machine_bitlocker_volume.conversion_status eq fully encrypted"
```

_get machines with the software title 'arduino' installed:_

```
"?filtering=software.name eq arduino"
```

_get machines belonging to the smart label `D - SmartLabel - Test`_

```
"?shaping=machine all&paging=limit ALL&filtering=label.name eq D - SmartLabel - Test"
```

_get the registry uninstall strings for all Software Inventory products whose name contains 'vmware'_

```
"?paging=limit ALL&shaping=software ALL&filtering=software.name co vmware"
```

**Get-SmaServiceDeskTicket**

_return additional ticket information_

```
"?shaping= hd_ticket all,status limited,owner limited,submitter limited,category limited"
```