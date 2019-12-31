# Schema
## users
| column_name     | data type | additional info                  |
| --------------- |:---------:| -------------------------------- |
| id              | integer   | null:false, unique:true, indexed |
| username        | string    | null:false, unique:true          |
| email           | string    | null:false, unique:true          |
| ~~hardiness_zone ~~ | ~~integer~~   | ~~determined by user-input location~~|
| password        | string    | null:false, unique:true          |
| timestamps      | datetime  | null:false                       |
----------
## plants
| column_name     | data type | additional info                  |
| --------------- |:---------:| -------------------------------- |
| id              | integer   | null:false, unique:true, indexed |
| name            | string    | null:false, unique:true          |
| latin_name      | string    | null:false, unique:true          |
| soil            | string    | null:false                       |
| light           | string    | null:false                       |
| frequency       | integer   | null:false; frequency of watering|
| water           | string    | null:false;                      |
| misc            | string    |                                  |
| imgUrl          | string    |                                  |
| timestamps      | datetime  | null:false                       |
## owned_plants
| column_name     | data type | additional info                  |
| --------------- |:---------:| -------------------------------- |
| id              | integer   | null:false, unique:true, indexed |
| userId         | integer   | null:false, unique:true, indexed |
| plantId        | integer   | null:false, unique:true, indexed |
| nickname        | integer   | null:false, unique:true, indexed |
## Future Development:
* Followed Plants
* Last watered (in owned plants)