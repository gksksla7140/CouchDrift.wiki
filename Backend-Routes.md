## HTML
* ```GET``` StaticPagesController#root

## API Endpoints

 ### ``` users ```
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

### ```review``` 
* ``` POST /api/hostings/:hosting_id/reviews ``` - add the review for the hosting
* ``` DELETE /api/hostings/:hosting_id/reviews/:review_id ``` -deletes the review if you are the author of the rivew

* ``` PATCH /api/hostings/:hosting_id/reviews/:review_id ``` - edit the review if you are the author of the review