# ```Schema```


## ```Users```
| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| ```id  ```         | integer   | not null, primary key|
| ```email ```      | string      |   not null, indexed unique |
| ```username ```  | string      |    not null, indexed unique |
 |```password_digest```| string      |   not null|
| ```session_token ``` | string      |    not null, indexed, unique|
 |```fname```| string      |   null: false  |
 |```lname```| string     |   null: false |
 |```hosting```| boolean      |   default: false |
 |```about```| text      |   optional |
 |```age```| integer     |   null: false |
 |```sex```| string     |   M or F |
| ```created_at```| datetime| not null|
|```updated_at```| datetime| not null|



## ```reviews```
| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| ```id       ```    | integer   | not null, primary key|
| ```hosting_id  ```     | integer     |   not null, indexed |
 |```author_id``` | integer      |   not null|
| ```title ``` | string      |    not null|
| ```body ``` | text      |    not null|
| ```created_at ``` | date      |    not null|
| ```updated_at ``` | date      |    not null|

* ```user_id``` refer to ```users```
* ``` hosting_id ``` refers to ```hostings```



## ```hostings```

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| ```id       ```    | integer   | not null, primary key|
| ```host_id  ```     | integer     |   not null, indexed |
 |```city_id``` | integer      |   not null|
| ```address ``` | string      |    not null|
| ```long ``` | float      |    not null|
| ```lat ``` | float      |    not null|
 |```img    ``` | string      |   not null |
 |``` rating ``` | integer      |   default: 0 |
 |``` ratingCounts ``` | integer      |   default: 0 |
|``` description ``` | string      |   not null |
| ```created_at```| datetime| not null|
|```updated_at```| datetime| not null|

* ```city_id``` refers to ```cities```
* ``` host_id``` refers to ```users```
* ```guest_id``` refers to ```users```




## ```bookings``` 

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| ```id      ```     | integer   | not null, primary key|
| ```hosting_id   ```    | integer     |   not null, indexed |
| ```guest_id ```  | integer      |   not null |
 |```start_date``` | date      |   not null|
| ```end_date ``` | date      |    not null|
 |```status  ```   | string      |   default: PENDING|
| ```created_at```| datetime| not null|
|```updated_at```| datetime| not null|

```hosting_id``` refers to ```hostings```
```guest_id``` refers to ```users```


## ```necessities``` 

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| ```id      ```     | integer   | not null, primary key|
| ```hostings_id ```      | integer     |   not null, indexed |
 |```wifi  ```  | boolean      |   default: false|
 |```shower  ```  | boolean      |   default: false|
 |```TV   ``` | boolean      |   default: false|
 |```Bathroom ```   | boolean      |   default: false|
 |```Blanket  ```  | boolean      |   default: false|
 |```electricity  ```  | boolean      |   default: false|
 |```pet_allowed  ```  | boolean      |   default: false|
 |```laundry   ``` | boolean      |   default: false|
|```maxGuests  ```  | integer      |   default: 1|
|```electricity  ```  | boolean      |   default: false|
|```kitchen   ``` | boolean      |   default: false|
| ```created_at```| datetime| not null|
|```updated_at```| datetime| not null|

```hostings_id```  refers to ```hostings```


## ```cities```

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| ```id      ```     | integer   | not null, primary key|
| ```name    ```   | string     |   not null, indexed |
 |```picture  ```  | string      |   not null|
 |```zipcode ```   | integer      |   not null|
 |```state  ```  | string      |   notnull|
| ```created_at```| datetime| not null|
|```updated_at```| datetime| not null|









