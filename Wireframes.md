# React Component Hierarchy with Wireframes
## Functional Component Hierarchy
* Root
    * App
        * NavBar
        * MainPage
        * Footer
## NavBar
* NavBar
    * Components:
        * SessionButtonsContainer + SessionButtons
            * State: session

## HomePage

* Route: /
    * State: None
    * Components: 
        * SessionContainer + SessionButtons

![Here's some wireframes](https://github.com/nmhalloran/modern-hospitium/wiki/Wireframes/_edit)

## Session
* SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login


UsersSearch
UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)
user-search

ProfileIndexContainer + ChirpIndex
Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)


