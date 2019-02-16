Currently only Unity is officially supported. But you might be using Unreal Engine or any other engine, if you wan't to use GameObjectDatabase you can write youre own client.
Protocol is very simple, it is based on websocket for communication and use a binary protocol.

### Connecting and authenticating to GameObjectDatabase

Connecting to UOB is made using the following endpoint `ws://<host address>:<port>/?token=<access key>`.  
Connection request that does not contains token field or ones that does not match it are rejected and client is disconnected.

### Serialized GameObject format
  
In GameObjectDatabase, every object should be serialized under the following format :

| Name| x | y | z | data length | data |
| --- | --- | --- | --- | --- | --- |
| **Type** | float | float | float | integer | byte[] |

### Requests

Every request should start by an id, this id is a byte that indicate to GOB what to do with the request.

#### PUSH

Push requests are used to send modified objects or newly-created ones to the database.  
Request composition :  

| Name| id | object count | objects |
| --- | --- | --- | --- |
| **Type** | byte| integer | [GameObject](https://github.com/JulienLavocat/UnityObjectDatabase/wiki/Wrtting-your-own-client#serialized-gameobject-format)[] |
| **Value** | 0 | ? | ? |

#### FIND Between

FIND Between is a mandatory request for every client implementation, other requests (like FIND Around) are translated to a FIND Between request by GOB.
This request is used to find every objects between 2 points

|Name|id|position1.x|position1.y|position2.x|position2.z
|--|--|--|--|--|--|
|**Type**|byte|float|float|float|float|
|**Value**|1|?|?|?|?|

#### FIND Around

Find around is not an optional request, it is used to find every objects around a point, in a certain radius

|Name|id|position1.x|position1.y|radius
--|--|--|--|--|
|**Type**|byte|float|float|float|
|**Value**|2|?|?|?|
