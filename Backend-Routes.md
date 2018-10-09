## HTML
* ```GET``` StaticPagesController#root

## API Endpoints

``` ### users ```
   * ```GET /api/users ``` - returns the user info of displayed hostings 
   * ``` POST /api/users ``` - sign up


### ```session``` 
* ```POST /api/session``` -log in 
* ``` DELETE /api/session ``` - log out

### ```hostings```

* ``` GET /api/hostings``` -returns  relevant hostings
* ``` GET /api/hostings/:id``` -returns a hosting
* ``` POST /api/hostings``` -create a hosting
* ```PATCH /api/hostings/:id``` -edit a chirp
* ``` DELETE /api/hostings/:id``` delete a hosting

### ```bookings```
* ``` POST /api/hostings/:hosting_id/bookings```-  makes a booking
* ``` DELETE /api/hostings/:hosting_id/bookings```- deletes a booking