# Schema
## users
| column_name     | data type | additional info                  |
| --------------- |:---------:| -------------------------------- |
| id              | integer   | null:false, unique:true, indexed |
| username        | string    | null:false, unique:true          |
| email           | string    | null:false, unique:true          |
| hardiness_zone  | integer   | determined by user-input location|
| password        | string    | null:false, unique:true          |
| timestamps      | datetime  | null:false                       |
----------
## plants
| column_name     | data type | additional info                  |
| --------------- |:---------:| -------------------------------- |
| id              | integer   | null:false, unique:true, indexed |
| name            | string    | null:false, unique:true          |
| latin_name      | string    | null:false, unique:true          |
| soil            | text      | null:false                       |
| light           | text      | null:false                       |
| frequency       | integer   | null:false; frequency of watering|
| water           | text      | null:false;                      |
| misc            | text      |                                  |
| imgUrl          | text      |                                  |
| timestamps      | datetime  | null:false                       |
## owned_plants
| column_name     | data type | additional info                  |
| --------------- |:---------:| -------------------------------- |
| id              | integer   | null:false, unique:true, indexed |
| user_id         | integer   | null:false, unique:true, indexed |
| plant_id        | integer   | null:false, unique:true, indexed |
| nickname        | integer   | null:false, unique:true, indexed |
## Future Development:
* Followed Plants
* Last watered (in owned plants)