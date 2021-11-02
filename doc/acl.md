# Access Control Lists

Disclaimer: this documentation is not final and is subject to change during development.

[[_TOC_]]

## Introduction

Access control is important when dealing with untrusted parties. Access rights must be verified at
the border of the host resident firmware. Internal components (within the firmware) are 
assumed to be trusted and can communicate freely using
the available bus. This means that ACL verification is needed when

- a service on the host requests something from a service in a container
- a service in a container requests something from a service on the host
- an external controller requests something from a service on the host
- an external controller requests something from a service in a container

Note that this last type of request will pass through the host system before being forwarded to the
container.

## Who is responsible for ACL verification?

When USP is used, it makes sense to put the USP agent in charge of ACL verification. Any request
incoming from an external USP controller or an untrusted controller in a container should pass
through the USP agent. This agent will verify the role of the requesting endpoint-id and will either
execute/forward the request or will reply with an error message that indicates invalid access.

It is also possible that access to the gateway is requested using the web-ui, a mobile application or something else entirely.
In these cases the USP agent is not involved, and ACL verification must be performed by the component
which is responsible for managing the communication with the requesting party, which is why the ACL 
verification functions are written in a library. This allows for easy reuse of these functions by
various components.

> Note: For convenience this document will mainly mention the communication between a USP controller
> and agent, but the same methodology must be usable for different processes that verify acces
> rights at the borders.

## How are ACLs implemented?

The TR-181 specification in combination with the USP specification give a good indication of how
ACLs should be implemented. This is documented in the `Device.LocalAgent.ControllerTrust.` object
and more specifically the `ControllerTrust.Role.{i}.` and `ControllerTrust.Role.{i}.Permission.{i}.`
sub-objects. Section `14.9.2 Roles (Access Control)` of the USP specification gives more information
on how these objects need to be implemented. Implementation of this object would be sufficient to
have role based access control.

The general idea is the following. Any controller has one or more roles which are listed in the
`LocalAgent.Controller.{i}.AssignedRole` list. So this list contains references to instances in the
`ControllerTrust.Role.{i}.` data model. The permissions of each role are described in the
`ControllerTrust.Role.{i}.Permission.{i}.` data model.

> Note: There is also a `LocalAgent.Controller.{i}.InheritedRole` which is related to the
> `LocalAgent.ControllerTrust.Credential.{i}.Role`, but this is not yet discussed to keep things
> simple.

Every `Permission` instance has a comma separated list of data model paths in the `Targets`
parameter. This list of `Targets` can contain search paths, which makes it a bit more difficult to
match incoming requests with these `Targets`. The `Permission` instance has 4 more parameters to
indicate read, write, execute and notify access for `parameters`, `objects`, `instances` and
`commands/events`. These parameters are respectively named `Param`, `Obj`, `InstantiatedObj` and
`CommandEvent`. This is useful because you may need a rule that allows read/write access to
`parameters`, but forbids adding or deleting instances. Because there can be an overlap in the
objects/parameters/... specified in `Targets`, there is also an `Order` parameter to specify the
precedence of different `Targets`. A `Permission` instance with a higher `Order` takes priority over
an instance with a lower `Order`.

> Note: When an entry of a Targets parameter is a Partial Path, the permissions are associated to
> that Object and any child Object/Parameter. This is as specified in TR-181.

If this was implemented as is, it would likely be sufficient to comply with the access control
requirements, however we don't want to add a massive table of ACL entries to the data model. A
better alternative is to keep these ACLs in separate files. So the idea is to implement the
`ControllerTrust` data model functionality, but keep a lot of information saved in ACL files
instead of in the data model. 

### ACL validation steps

To be able to efficiently validate access control, the validation process is split up into multiple
steps:

- Collecting access rules and merging them together
- Resolving search paths
- Validating access rights

#### Collecting access rules and merging them together

Access rules can generally be defined in 2 ways:

- By adding them to ACL files
- By adding instances to the `Device.LocalAgent.ControllerTrust.Role.{i}.Permission.{i}.` data model

At boot time a set of ACL files will be present in a specific folder and some default values could
be read in for the `ControllerTrust` data model. At any time, these rules can be updated by adding
extra ACL files or new rules to the data model. 

Whenever something changes, the correct access rights need to be recalculated because these changes
could override any of the existing rules. Therefore, there needs to be a master ACL file for each
role that contains all the current rules for that role. The goal of this master ACL file is to have
a file with rules, which can easily be evaluated whenever a request arrives. Instead of collecting
and merging the access rules every time a request arrives, it is only done once at boot time and
only repeated if something changes. This simplifies ACL verification to a simple look-up in a file
(after search paths have been resolved).

#### Resolving search paths

ACL rules can contain search paths which need to be resolved before it is known which instances they
apply to. A set of permissions could for example be specified for the path
`Device.WiFi.Radio.[Enable == False].` if a controller is only allowed to read and configure
things for disabled radios. The `Enable` parameter of each radio could change at any time, which
makes it impossible to resolve this search path in advance. It can only be resolved once a request
for `Device.WiFi.Radio.` arrives.

So the master ACL file for each role can contain search paths that need to be resolved before you
can figure out if the requester has the right permissions. To minimize the overhead introduced by
search paths, they will only be resolved for paths starting from a root path. In other words, if
a request arrives for `Device.WiFi.` or one of its child objects, then search paths will only be
resolved if they start with `Device.WiFi.`.

#### Validating access rights

After the possible search paths have been resolved, the validation process will consist of a simple
lookup of the requested path. Depending on the type of request, a different response can be given.
For an `Add`, `Delete`, `Set`, `GetInstances` and `Operate` the response could be a boolean value
`true` or `false` to indicate whether the operation is allowed. For a `Get` or `GetSupportedDM`
message things are a bit more complicated, because there could be limited permissions. Using the
same example as above, a controller might only have read permissions on enabled radios (dummy use
case). Then the response to a Get request for `Device.WiFi.Radio.` can only contain information
about enabled radios. This means part of the response will need to be filtered before sending
anything back to the requesting controller.

For a `Get` message there is an additional requirement. Searching for instances using wildcards or
search paths is only allowed if the controller has the correct access rights. These access rights
are granted by setting the `r` flag in the `InstantiatedObj` parameter of the ACLs. If a `Get`
request containing a search path arrives, the first thing that is checked is whether this flag is
set for the provided path.

### USP permission mapping to bitmask

In obuspa, all permissions listed in the `Permission.{i}.` data model are mapped to bits in a
bitmask. The bits in the bitmask are defined as follows:

```C
//------------------------------------------------------------------------------
// Bits in bitmask defining permissions. If the bit is set, then the permission is granted
#define AMXA_PERMIT_GET                0x0001 // Grants the capability to read the value of the Parameter via Get and read the meta-information of the Parameter via GetSupportedDM.
#define AMXA_PERMIT_SET                0x0002 // Grants the capability to update the value of the Parameter via Add or Set.
#define AMXA_PERMIT_ADD                0x0004 // Grants no capabilities for Static Objects. Grants the capability to create a new instance of a Multi-Instanced Object via Add
#define AMXA_PERMIT_DEL                0x0008 // Grants the capability to remove an existing instance of an Instantiated Object via Delete (e.g. Device.LocalAgent.Controller.1.).
#define AMXA_PERMIT_OPER               0x0010 // Grants the capability to execute the Command via Operate, but grants no capabilities to an Event.

#define AMXA_PERMIT_SUBS_VAL_CHANGE    0x0020 // Grants the capability to use this Parameter in the ReferenceList of an Event or ValueChange Subscription.
#define AMXA_PERMIT_SUBS_OBJ_ADD       0x0040 // Grants the capability to use this Object in the ReferenceList of an Event or ObjectCreation (for multi-instance objects only) Subscription.
#define AMXA_PERMIT_SUBS_OBJ_DEL       0x0100 // Grants the capability to use this Instantiated Object in the ReferenceList of an Event or ObjectDeletion Subscription
#define AMXA_PERMIT_SUBS_EVT_OPER_COMP 0x0200 // Grants the capability to use this Event or Command in the ReferenceList of an Event or OperationComplete Subscription.

#define AMXA_PERMIT_GET_INST           0x0080 // Grants the capability to read the instance numbers and unique keys of the Instantiated Object via GetInstances. Also allows the use of search paths in get operations.
#define AMXA_PERMIT_OBJ_INFO           0x0400 // Grants the capability to read the meta-information of the Object via GetSupportedDM.
#define AMXA_PERMIT_CMD_INFO           0x0800 // Grants the capability to read the meta-information of the Command (including input and output arguments) and Event (including arguments) via GetSupportedDM.

#define AMXA_PERMIT_NONE               0x0000 // Grants no capabilities
#define AMXA_PERMIT_ALL                0xFFFF // Grants all capabilities
```

The following table shows which bits are enabled by the `Param`, `Obj`, `InstantiatedObj` and
`CommandEvent` entries in the `Permission.{i}.` data model:

| Data model param | rwxn | Bit                            |
| ---------------- | -    | ------------------------------ |
| Param            | r    | AMXA_PERMIT_GET                |
|                  | w    | AMXA_PERMIT_SET                |
|                  | x    |                                |
|                  | w    | AMXA_PERMIT_SUBS_VAL_CHANGE    |
|                  |      |                                |
| Obj              | r    | AMXA_PERMIT_OBJ_INFO           |
|                  | w    | AMXA_PERMIT_ADD                |
|                  | x    |                                |
|                  | w    | AMXA_PERMIT_SUBS_OBJ_ADD       |
|                  |      |                                |
| InstantiatedObj  | r    | AMXA_PERMIT_GET_INST           |
|                  | w    | AMXA_PERMIT_DEL                |
|                  | x    |                                |
|                  | w    | AMXA_PERMIT_SUBS_OBJ_DEL       |
|                  |      |                                |
| CommandEvent     | r    | AMXA_PERMIT_CMD_INFO           |
|                  | w    |                                |
|                  | x    | AMXA_PERMIT_OPER               |
|                  | w    | AMXA_PERMIT_SUBS_EVT_OPER_COMP |

This bitmask is reused here to quickly check if a certain bit is set.

## ACLs in JSON format

ACL files will be written in JSON format and with the following elements:

```json
{
    "Data.Model.Path.": {
        "Order": <int>,
        "Param": "rwxn",
        "Obj": "rwxn",
        "InstantiatedObj": "rwxn",
        "CommandEvent": "rwxn",
    },
    ...
}
```

The meaning of each permission element is as explained above. When no permissions are granted for a
certain element, the corresponding character needs to be replaced by a dash `-`. The order will work
just like the `Device.LocalAgent.ControllerTrust.Role.{i}.Permission.{i}.Order` parameter. A higher
order has precedence over a lower order.

> IMPORTANT
> 
> It is very important that all permissions at a certain object level in the hierarchy are mentioned
> explicitly in the ACL rules. If rules for a certain type of object path are missing, it is assumed
> that the controller has no permissions for these data model paths.
> To clarify, consider the following ACL file:

```json
{
    "DHCPv4.": {
        "Order": 1,
        "Param": "rwxn",
        "Obj": "rwxn",
        "InstantiatedObj": "rwxn",
        "CommandEvent": "rwxn"
    },
    "DHCPv4.Server.": {
        "Order": 2,
        "Param": "r---",
    }
}
```

One could think that the second rule in this file only restricts parameter access for the
`DHCPv4.Server.` object, but because there is no information presented about `Obj`,
`InstantiatedObj` and `CommandEvent` paths, it is assumed that no permissions are granted for these
paths from this level onwards (i.e. for all deeper levels as well). If permissions are granted, they
need to be mentioned explicitly. When permission information is missing, it is assumed that no
permissions are granted.

### ACL rules for Get Supported Data Model messages (GSDM)

The `r` flag used in `Param`, `Obj` and `CommandEvent` permissions indicates whether meta-data can
be read from parameters, objects, commands and events using GSDM messages. Note that the target
paths for these rules work a bit different than for the other operations. It does not make sense to
restrict GSDM access when the target path is an instance or wildcard, because it is not possible to
execute a GSDM operation on these types of paths (in the current version of the USP specification).

Consider the following example:

```json
{
    "DHCPv4.Client.1.": {
        "Order": 1,
        "Param": "-wxn",
        "Obj": "rwxn",
        "InstantiatedObj": "rwxn",
        "CommandEvent": "rwxn"
    },
    "DHCPv4.Server.Pool.*.": {
        "Order": 2,
        "Param": "rwxn",
        "Obj": "-wxn",
        "InstantiatedObj": "rwxn",
        "CommandEvent": "rwxn"
    },
    "DHCPv4.Relay.Forwarding.[Enable == True].": {
        "Order": 3,
        "Param": "rwxn",
        "Obj": "rwxn",
        "InstantiatedObj": "rwxn",
        "CommandEvent": "-wxn"
    }
}
```

> ! WARNING !
> Some people within BBF believe that wildcarded paths do make sense for supported paths. It is
> possible that paths containing an asterisk should be replaced by supported paths with {i} before
> evaluating the ACLs. This is currently undocumented anywhere in TR-369 and TR-181, so it is left
> up to the implementation.

The first rule makes sense for Get messages to prevent a controller from reading parameter values,
but it does not make sense for GSDM messages, because it is not possible to invoke a GSDM operation
using `DHCPv4.Client.1.` as an input path. 

> ! WARNING !
> In USP version 1.2 it will be allowed to execute a get supported dm operation on an instance path.
> This is useful when different instances have diverging paths (e.g. different parameters). Perhaps
> it will then make sense to take search paths, wildcards and instance numbers into account.
> See [USP-542](https://issues.broadband-forum.org/browse/USP-542) for details.

If there is a need to restrict access to meta-data for Client objects, an additional rule must be 
added with a target path of `DHCPv4.Client.` and with an order that is lower than the first rule.
If the order for the rule with `DHCPv4.Client.` is higher than the order for `DHCPv4.Client.1.`,
then only the first rule will be used, because it applies recursively to all sub-objects and it has
precedence due to its higher order.

Both the second and third rule don't make any sense. They only restrict access to meta-data for
objects, commands or events using a GSDM message, but it is not possible to use wildcards or search
paths in GSDM messages. Consequently, neither of these rules will do anything and there is also no
need to resolve search paths or wildcards present in the ACL rules before fitering GSDM responses.
If access to meta-information must be restricted for the `Pool` or `Forwarding` object, the rules
should be applied to the parent path path i.e. `DHCPv4.Server.Pool.` or
`DHCPv4.Relay.Forwarding.`.

Interesting note from USP-542:

> If the Agent encounters a diverging Supported Data Model, e.g. due to the use of different Mounted Objects underneath a Mountpoint, the Agent will skip the traversal of the children Objects without adding any information to the Response and continue processing with the next unambiguous Object. The Supported Data Model of such divergent Objects can only be obtained by specifically using Instantiated Object Paths in the `obj_paths` field.

## Who can create ACL files?

It is possible to add ACL files in the component repository. This gives the implementor of the
component the ability to define which roles are allowed to access its data model. During
installation, they can then be installed in a designated directory such as `/etc/acl`. The
permissions of this directory should be limited at runtime. Only a process with sufficient system
access rights is able to add or remove ACL files from this directory. This is needed to ensure
untrusted processes can't override the ACL files.

It is also possible to define all or a subset of ACL files at config level. It does not many how
many files there are as long as they are written in the correct format.

At run time it is also possible to override or extend ACL rules by using the
`LocalAgent.ControllerTrust.` data model directly.

### Installation of ACL files by reduced agents

Some parts of the data model will be provided by reduced agents in the cloud or in a container.
These reduced agents need to be able to publish their ACLs so that the components which are responsible for ACL verification can accomplish their task. This could be accomplished in either of two ways:

- the reduced agent pushes its ACL files to the designated directory; or

- the reduced agent is permitted to update the 
`Device.LocalAgent.ControllerTrust.Role.{i}.Permission.{i}.` data model with permissions for their
data model.

In both cases some sort of validation is needed to ensure that the reduced agent is only able to update
rules for its own registered data model. Further work is needed in this area.
