# Frontend Routes and Components
The components are organized as follows: 
*  `Root`
   * `App` 
     * `NavBar`
        * `/region`
           * `RegionLocDropdown`
        * `/user_dropdown`
           * `UserDropdownMenu`
        * `/user_cal`
           * `UserCalendar`
     * (main component goes here) 
     * `Footer` 

### Main component routes: 
homepage: 
* `/login`
   * `SessionForm` 
* `/signup`
   * `SessionForm`
* `/search`
   * `SearchBar` 
* `/top_area_cuisines`
   * `TopCuisinesInArea`
* `/featured_areas`
   * `FeaturedAreasMenu`
* `/international_featured_areas`
   * `InternationalFeaturedAreasMenu`

restaurant page: 
* `/restaurant/:restaurantId`
   * `Restaurant`
      * `RestaurantPhotos`
   * `ReviewsIndex`
      * `ReviewsIndexItem`
   * `MakeReservationForm`

restaurant search results: 
* `/restaurants`
   * `RestaurantIndexItem `
      * `RestaurantPhotos`
   * `SearchFilterSideBar `
   * `SearchBar` 
   * `SortByDropdown`

user profile area: 
* `/user_profile`
   * `UpcomingReservations`




