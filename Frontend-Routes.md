## Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `ProjectIndexContainer`
    * `ProjectIndex` (Project Index Page)
      * `ProjectIndexItem`
* `/signin`
  * `SessionFormContainer`
  * `SessionForm` (Sign In Page)
* `/signup`
  * `SessionFormContainer`
  * `SessionForm` (Sign Up Page)
* `/projects/new`
  * `NewProjectFormContainer` 
    * `NewProjectForm` (Create a new project)
* `/category/:category_name`
  * `CategoryIndexContainer` (Projects by Category)
    * `CategoryIndex` 
      * `CategoryIndexItem` 
* `/discover`
  * `ProjectIndexContainer`
    * `ProjectIndex` (Project Index Page for All)
      * `ProjectIndexItem`
* `/projects/:projectId`
  * `ProjectShowContainer` (Project Show Page for Specific Project)
    * `ProjectShow`
* `/projects/:projectId/edit`
  * `EditProjectFormContainer` 
    * `EditProjectForm` (Project Edit Page for Specific Project)
* `/projects/:projectId/pledge` 
  * `PledgeFormContainer`
  * `PledgeForm` (New Pledge Page for Specific Project)
* `/search`
  * `ProjectIndexContainer`
    * `ProjectIndex` (Project Index Page for Search Result)
      * `ProjectIndexItem`
* `/profile/:userId`
  * `UserShowContainer`
    * `UserShow` (User Profile Show Page)
