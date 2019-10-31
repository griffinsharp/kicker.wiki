## Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `ProjectIndex` (Project Index Page)
    * `ProjectIndexItem`
* `/login`
  * `SessionForm` (Sign In Page)
* `/signup`
  * `SessionForm` (Sign Up Page)
* `/start`
  * `ProjectForm` (Create a new project)
* `/cat/:category_name`
  * `CategoryShow` (Category Show Page by Category)
* `/discover`
  * `ProjectIndex` (Project Index Page by All)
    * `ProjectIndexItem`
* `/projects/:projectId`
  * `ProjectShow` (Project Show Page for Specific Project)
  * `ProjectComponent`
    * `ProjectSummaryComponent` (Pledge Amount, Video, Pledge Goal, etc.)
    * `ProjectRewardsComponent` (Various Reward Tiers on Sidebar)
    * `ProjectSectionComponent` (Campaign, FAQ, etc.)
* `/projects/:projectId/edit`
  * `Project Form` (Project Edit Page for Specific Project)
* `/projects/:projectId/pledge`
  * `Pledge Form` (New Pledge Page for Specific Project)
* `/search`
  * `ProjectIndex` (Project Index Page for Search Result)
    * `ProjectIndexItem`
* `/profile/:userId`
  * `User Show` (User Profile Show Page)
* `/profile/:userId/edit`
  * `User Edit` (User Profile Edit Page)
