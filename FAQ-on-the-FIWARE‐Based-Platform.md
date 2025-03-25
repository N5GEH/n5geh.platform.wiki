# FAQ about FIWARE
Disclaimer: This document is a drafted based on an internal workshop.
The content mainly reflects the authors' experience and may not be accurate or complete.

## Table of Questions
- [What is the purpose of FIWARE?](#what-is-the-purpose-of-fiware)
- [Which entity types should be defined for an entity?](#which-entity-types-should-be-defined-for-an-entity)
- [When should Service-Path be used?](#when-should-service-path-be-used)
- [When can Autoprovisioning be used effectively?](#when-can-autoprovisioning-be-used-effectively)
- [How are Service Group (Config Group) and Device/Entity mapped?](#how-are-service-group-config-group-and-deviceentity-mapped)
- [Which parameters of Service Group have what meanings and effects? Is there a list of necessary parameters?](#which-parameters-of-service-group-have-what-meanings-and-effects-is-there-a-list-of-necessary-parameters)
- [When is the use of IoT Agents appropriate? Are there alternatives to IoT Agents?](#when-is-the-use-of-iot-agents-appropriate-are-there-alternatives-to-iot-agents)
- [Can Commands have metadata? If so, how can they be used effectively?](#can-commands-have-metadata-if-so-how-can-they-be-used-effectively)
- [Can Entity Name be equated with Device ID and Attribute Name with Object ID?](#can-entity-name-be-equated-with-device-id-and-attribute-name-with-object-id)
- [How can temporary entities or temporary attributes be used for analysis?](#how-can-temporary-entities-or-temporary-attributes-be-used-for-analysis)
- [Which version should be used for individual GEs (Generic Enablers)?](#which-version-should-be-used-for-individual-ges-generic-enablers)
- [Should one create multiple individual subscriptions or a broad subscription? What is the difference between these approaches?](#should-one-create-multiple-individual-subscriptions-or-a-broad-subscription-what-is-the-difference-between-these-approaches)


### What is the purpose of FIWARE?

FIWARE serves as an IoT platform for the standardized collection of sensor data and devices over the Internet. It offers:

- **IoT Middleware** for harmonizing heterogeneous data.
- **Standardized APIs and data formats** for automated data management and unified data access.
- **Semantic data description** (definition of relationships between entities).

FIWARE is not just a pure data pipeline for transferring data from A to B; it provides data infrastructure in a unified way.

### Which entity types should be defined for an entity?

The choice of entity types is unlimited, primarily depending on the use case. It is recommended to use known schemas, such as [BRICK](https://brickschema.org/), [Smart Data Models](https://smartdatamodels.org/), or [schema.or](https://schema.org/).

Generally, there are two approaches to defining your entity types:

- **Bottom-Up: Device-Oriented** – Each type of real object has its own entity type.
  - **Advantage:** More efficient implementation, clear distinction of entities.
  - **Disadvantage:** Many entity types will emerge.
- **Top-Down: Function-Oriented** – Entity types are based on usage and purpose.
  - **Advantage:** Uniform data schema for different objects.
  - **Disadvantage:** Initially not intuitive; adjustments are often required afterward.

### What is Fiware-ServicePath  and when should it be used?

`Fiware-ServicePath` create extra segments inside a tenant, i.e., `Fiware-Service`.
Currently, we do not use `Service-Path`, because it introduces additional complexity to data queries.

If database separation/multi-tenancy is a use case, multiple `Fiware-Service` can be used. For more information, refer to the [Multi-Tenancy Database Separation](https://fiware-orion.readthedocs.io/en/3.11.0/admin/database_admin.html#multiservicemultitenant-database-separation) documentation.

### When can Autoprovisioning be used effectively?

The prerequisite for using Autoprovisioning effectively is that data models of certain entity types are defined in individual service groups.
Autoprovisioning is useful when an unknown or hard-to-predict number of devices need to communicate with the platform, so that unknown devices can also establish a connection and follow the defined data model without manual intervention.

### How are Service Group (Config Group) and Device/Entity mapped?

Using the `apikey`, only messages are mapped to the Service Group. However, Service Groups within the same service are not isolated from each other. Therefore, you can access all devices in the associated service through a Service Group, for example, to update a value.

It is recommended to define one Service Group per entity type. However, Service Group will not validate the entity type.
To avoid unexpected attribute updates, which might violate the data models, you can set `explicitAttribute` in the Service Group to `True`.

### Which parameters of Service Group (or Config Group) have what meanings and effects (e.g., `apikey`)? Is there a list of necessary parameters?

Refer to the official documentation to see all available parameters: [Config Group Data Model](https://iotagent-node-lib.readthedocs.io/en/latest/api.html#config-group-datamodel)

Based on our experience, the following parameters are the most important:

1. **`apikey`**: The API key is used to map downlink or uplink messages to service groups.
2. **`autoprovisioning`**: If set to `true`, the IoT Agent will automatically create a new device based on the mapped service group.
3. **`explicitAttribute`**: If set to `true`, the IoT Agent will only update attributes that are explicitly defined in the service group.
4. **`entity_type`**: The entity type is used to represent the type entity, i.e. indicating the data model of devices.
5. **`resource`**: The resource is used to define what kind of payload format the IoT Agent should expect, for example, `json`.
6. **`transport`**: The transport is used to define the protocol used to communicate with the device, for example, `mqtt`.

### When is the use of IoT Agents appropriate? Are there alternatives to IoT Agents?

A device-interface is necessary because the Context Broker only supports NGSI, i.e., HTTP-based requests.
IoT Agents is an official device-interface, acting as translators of different messaging protocols (e.g., MQTT) to NGSI.
We most commonly use the **IoT Agent JSON**.

For generic MQTT messages with JSON as the data format, you can also use the [n5geh.tools.mqtt-gateway](https://github.com/N5GEH/n5geh.tools.mqtt-gateway):

### Can Commands have metadata? If so, how can they be used effectively?

No, Commands do not generate metadata in the Context Broker. If the need arises, notifications should be used instead.

Example to provision notification-based commands with **FiLiP**: [Notification-Based Command](https://github.com/RWTH-EBC/FiLiP/blob/master/examples/ngsi_v2/e14_ngsi_v2_notification_based_command.py)

### Can Entity Name be equated with Device ID and Attribute Name with Object ID?

In principle, this is possible.
However, if there is a multi-to-multi relationship between entities and devices, it is recommended to differentiate between both pairs.
This also allows the use of multi-entity functions, see: [Multi-Entity Support](https://iotagent-node-lib.readthedocs.io/en/latest/api.html#multientity-support)

### How can temporary entities or temporary attributes be used for analysis?

You can create entities or attributes temporarily and delete them afterward. 
However, this is an edge use case for FIWARE, especially when the data consumer and producer are simply two different processes on the same machine (in-memory databases might offer better functionality, such as Redis).
Because using FIWARE for temporary data exchange turns it into a pure data streaming tool, which may not be the optimal use case.

### Which version should be used for individual Generic Enablers (GEs)?

The exact versions depend on the necessary functionalities of the use case.
Comprehensive test cases are under development, which cover the most fundamental
functionalities of the GEs.
After implementing these test cases, the appropriate version for individual GEs can be better assessed.
Initially, you can refer to [`n5geh.platform`](https://github.com/N5GEH/n5geh.platform).

### Should I create multiple individual subscriptions or one generic subscription?

The general principle is: **As many as necessary.**
But for the sake of simplicity and ease of management, it is recommended to create individual subscriptions. Then it is clear which subscription is responsible for which (groups of) entities.

