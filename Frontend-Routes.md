## Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Home`
* `/start`
  * `ProjectForm` (Create a new project)
* `/cat/:category_name`
  * `CategoryShow` (Category Show Page)
* `/discover`
  * `ProjectIndex` (Project Index Page)
    * `ProjectIndexItem`
* `/projects/:project_id`
  * `ProjectShow` (Project Show Page)
* `/projects/:project_id/edit`
  * `Project Form` (Project Edit Page)
* `/projects/:project_id/pledge`
  * `Pledge Form` (New Pledge Page)
* `/search`
  * `ProjectIndex` (Project Index Page)
    * `ProjectIndexItem`
