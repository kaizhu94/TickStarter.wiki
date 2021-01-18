# Frontend Routes

* Components Structure:
  * `Root`
    * `App`
      * `NavBar`
        * `DiscoverTab`
        * `StartProjectTab`
        * `SearchBar`
        * `Login/Profile` (note: login will show profile tab)
          * `Logout`
      * `Homepage`
        * `CategoryIndex`
        * `Featured Project`
        * `RECOMMENDED Project`

***

* `/`
  * `home`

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
     * `CreatedProjectIndex`
       * `CreatedProjectIndexItem`
     * `BakcedProjectIndex`
       * `BackedProjectIndexItem`

***

* `/projects/:id/edit` (note: click on a created project on profile will direct to this route)
  * `ProjectFormContainer`
    * `ProjectFormIndex`
      * `ProjectFormIndexItem`

* `/projects/new` 
  * `NewProjectForm`

* `/projects/:id` (note: click on a project)
  * `Project Component`
    * `ProjetBackRewardContainer`

* `/projects/:id/back` (note: click on back)
  * `ProjectBackRewardIndex`
    * `ProjectBackRewardIndexItem`
      * `BackCreateForm`


***
* `/discover/advanced` (note: use the search bar will direct to this)
  * `AdvancedProjectsIndex`
    * `AdvancedProjectIndexItem`

* `/discover/categories` (note: click on discover tab will hit on this)
  * `CategoriesIndex`
    * `CategoriesIndexItem`

* `/discover/categories/:id`(note: click on category will direct to this)
  * `CategoriedProjectsIndex`
    * `CategoriedProjectIndexItem`

