# Frontend Routes

* Components Structure:
  * `Root`
    * `App`
      * `NavBar`
        * `ExploreTab`
        * `StartProjectTab`
        * `SearchBar`
        * `Login/Profile` (note: login will show profile tab)
          * `Logout`
      * home page

***

* `/`
  * `Splash`
* `/login`
  * `Session Form`
* `/Signup`
  * `Session Form`

***

* `/home`
   * `Featured Project`
     * `Project`
   * `RECOMMENDED Project`
     * `RecommendedProjectIndex`
       * `RecommendedProjectIndexItem`

***

* `/profile/:id` (note: click on profile tab will direct to this route)
  * `Profile Component`
     * `Created Project Index`
       * `Created Project Index Item`
     * `Bakced Project Index`
       * `Backed Project Index Item`
* `/profile/:userId/projects/:id/edit` (note: click on a project will direct to this route)
  * `ProjectFormContainer`
    * `Project Form Index`
      * `Project Form Index Item`

***

* `/projects/:id`
  * `Project Component`
    * `ProjetBackRewardContainer`
* `/projects/:id/back`
  * `Project Back Reward Index`
    * `Project Back Reward Index Item`

***
* `/discover/categories` (note: click on explore tab will hit on this)
  * `SubcategoriesIndex`
    * `SubcategoriesIndexItem`
* `/discover/categories/:id`(note: click on subcategory will direct to this)
  * `Projects Index`
    * `Project Index Item`

