## API Documentation

Work in Progress

### Movements

#### Create Movement

 - Create Movement ~/create_movement

#### List Movements

API that returns existing movements. If it's provided with an id it will only return movements with that matching id. If id is left blank it will return all movements.

 - List Movements ~/list_movements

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
| description | string | Description of movement |

#### Edit Movement

 - Edit Movement ~/edit_movement

#### Delete Movement

 - Delete Movement ~/delete_movement




### Workouts


### Logging / Recording the Workout