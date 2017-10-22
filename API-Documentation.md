## API Documentation

Work in Progress

### Movements

#### Create Movement

API to create new movements.

METHOD: PUT

_example URL_

** Request Params**

| Paramater | Type | Description | Required |
| --- | --- | --- | --- |
| name | string | Title | Yes |
| description | text | Description of movement | No |
 
parent_id:references:movements name:string description:text creator_id:references:users

**Responses**

| Response Field | Type | Description | Notes |
| --- | --- | --- | --- |


#### List Movements

API that returns existing movements. If it's provided with an id it will only return movements with that matching id. If id is left blank it will return all movements.

Method: GET

_example URL_

**Request Params**

| Paramater | Type | Description | Required |
| --- | --- | --- | --- |
| id | int | Unique id for a movement | No |

**Responses**

| Response Field | Type | Description | Notes |
| --- | --- | --- | --- |
| id | int | Unique id | - |
| name | string | Title | - |
| description | text | Description of movement |
| created_at | timestamp | When the object was created |
| updated_at | timestamp | When the object was last updated |


#### Edit Movement

METHOD: POST

_example URL_

** Request Params**

| Paramater | Type | Description | Required |
| --- | --- | --- | --- |

**Responses**

| Response Field | Type | Description | Notes |
| --- | --- | --- | --- |



#### Delete Movement

METHOD: DELETE

_example URL_

** Request Params**

| Paramater | Type | Description | Required |
| --- | --- | --- | --- |

**Responses**

| Response Field | Type | Description | Notes |
| --- | --- | --- | --- |


---


### Workouts


### Logging / Recording the Workout