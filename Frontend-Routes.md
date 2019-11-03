## Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

### Home
* `/`
  * `ProjectIndexContainer`
    * `ProjectIndex`
      * `ProjectIndexItem`

### Log In
* `/login`
  * `SessionFormContainer`
  * `SessionForm` (Log In Page)

### Sign Up
* `/signup`
  * `SessionFormContainer`
  * `SessionForm` (Sign Up Page)

### Project Show
* `/projects/:projectId`
  * `ProjectShowContainer` (Project Show Page for Specific Project)
    * `ProjectShow`

### Project Create
* `/projects/new`
  * `NewProjectFormContainer` 
    * `NewProjectForm` (Create a new project)

### Project Edit
* `/projects/:projectId/edit`
  * `EditProjectFormContainer` 
    * `EditProjectForm` (Project Edit Page for Specific Project)

### Pledge
* `/projects/:projectId/pledge` 
  * `PledgeFormContainer`
    * `PledgeForm` (New Pledge Page for Specific Project)

### Category 
* `/category/:category_name`
  * `CategoryIndexContainer` (Projects by Category)
    * `CategoryIndex` 
      * `CategoryIndexItem` 

### Discover
* `/discover`
  * `ProjectIndexContainer`
    * `ProjectIndex` (Project Index Page for All)
      * `ProjectIndexItem`

### Search
* `/search`
  * `ProjectIndexContainer`
    * `ProjectIndex` (Project Index Page for Search Result)
      * `ProjectIndexItem`

### User
* `/profile/:userId`
  * `UserShowContainer`
    * `UserShow` (User Profile Show Page)
