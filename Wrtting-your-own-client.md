Currently only Unity is officially supported. But you might be using Unreal Engine or any other engine, if you wan't to use UnityObjectDatabase you can write youre own client.
Protocol is very simple, it is based on websocket for communication and use a binary protocol.

### Connecting and authenticating to UnityObject Database

Connecting to UOB is made using the following endpoint `ws://<host address>:<port>/?token=<access key>`.  
Connection request that does not contains token field or ones that does not match it are rejected and client is disconnected.

### Serialized GameObject format
  
In UnityObjectDatabase, every object should be serialized under the following format :

| Name| x | y | z | data length | data |
| --- | --- | --- | --- | --- | --- |
| **Type** | float | float | float | integer | byte[] |

### Requests

#### PUSH

Push requests are used to send modified objects or newly-created ones to the database.  
Request composition :  

| Name| id | object count | objects |
| --- | --- | --- | --- |
| **Type** | byte| integer | GameObject[] |

#### FIND Between

#### FIND Around