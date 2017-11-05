## API Documentation

Work in Progress

### Reponses

All API endpoints will communicate following standard HTTP protocol.

### Authorization

At this point there is no API authorization implemented.




### Movements

#### Movement Object

| Field Name  | Type | Description |
| ---         | --- | --- |
| movement_id | int | unique id |
| parent_id   | int | used to group similar movements |
| name        | string | title |
| description | text | description of movement |
| created_at  | timestamp | when the object was created |
| updated_at  | timestamp | when the object was last updated |




#### Create Movement

Endpoint to create a new movement.

METHOD: POST

_example URL_

**Request**

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| parent_id | int | parent movement type | no |
| name | string | title | yes |
| description | text | description of movement | no |

**Response**

| Response Field | Type | Description |
| --- | --- | --- |
| movement_id | int | unique id |
| movement object | - | the entire movement object |

The movement_id will be automatically created and assigned as part of the request.



#### List Movements

Endpoint to request movement(s). If it's provided with an id it will return matching movements. If id is left blank it will return all movements.

Method: GET

_example URL_

**Request**

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| movement_id | int | unique id | No |

**Response**

| Response Field | Type | Description |
| --- | --- | --- |
| movement object | - | the entire movement object |



#### Edit Movement

Endpoint to update an existing movement.

METHOD: PUT

_example URL_

**Request**

| Paramater | Type | Description | Required |
| --- | --- | --- | --- |
| movement_id | int | unique id | yes |
| parent_id   | int | used to group similar movements | no |
| name        | string | title | no |
| description | text | description of movement |  no |


**Response**

| Response Field | Type | Description |
| --- | --- | --- |
| movement object | - | the entire movement object |



#### Delete Movement
Endpoint to delete a movement. The only thing returned will be a success or failure message.

METHOD: DELETE

_example URL_

**Request**

| Paramater | Type | Description | Required |
| --- | --- | --- | --- |
| movement_id | int | unique id | yes |

**Response**

| Response Field | Type | Description |
| --- | --- | --- |
| N / A | - | - |


---


### Workouts


### Logging / Recording the Workout