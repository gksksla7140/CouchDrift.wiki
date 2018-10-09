# Front-End-Routes

* ```Root ```

    * ```App```
        * ```navBar```
        * ```map ```
         * ```hostingindexlist```
         * ```hosting status ```
        * ```footer```


The following routes, defined in App, will render components between NavBar and Footer.

* ```/```
   * ```Home Page```
* ```/login```
   * ```Sessionform```
* ```/signup```
   * ```Sessionform```
* ```/hostings```
   * ```Map```
   * ```HostingIndex```
      * ```HostingIndexItem```
* ```/users/:userId```
   * ```ProfileInfo```
   * ```UserhostingIndex```
       * ```HostingIndexItem```
   * ```UserBookingIndex```
       * ```BookingIndexItem```
* ```/hostings/new```
   * ```HostForm```
* ```/bookings/new```
   * ```BookForm```
* ```/hostings/:hostingId```
    * ```HostShow ```
    * ```Link to BookForm```
* ```/hostings/hostId/edit```
    *  ```HostForm```

```