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

ProfileIndexContainer + ChirpIndex
Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)

ChirpShowContainer + ChirpShow
Route: /#/chirps/:chirpId
State: chirps[:id], users[:id]
chirp-show

ChirpFormContainer + ChirpForm
Route: /#/chirps/new and /#/chirps/:chirpId/edit
State:errors.chirpForm
chirp-form

Session
SessionFormContainer + SessionForm
Route: /#/login and /#/signup
State: errors.login
session-form

UsersSearch
UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)
user-search

React Component Hierarchy with Wireframes
Functional Component Hierarchy
Root
App
NavBar
MainPage
Footer
NavBar
NavBar
Components:
SessionButtonsContainer + SessionButtons
State: session
Note: All other components are rendered inside of MainPage

Chirps
ChirpIndexContainer + ChirpIndex
Route: /#/dashboard
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
dashboard

ProfileIndexContainer + ChirpIndex
Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)

ChirpShowContainer + ChirpShow
Route: /#/chirps/:chirpId
State: chirps[:id], users[:id]
chirp-show

ChirpFormContainer + ChirpForm
Route: /#/chirps/new and /#/chirps/:chirpId/edit
State:errors.chirpForm
chirp-form

Session
SessionFormContainer + SessionForm
Route: /#/login and /#/signup
State: errors.login
session-form

UsersSearch
UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)
user-search
React Component Hierarchy with Wireframes
Functional Component Hierarchy
Root
App
NavBar
MainPage
Footer
NavBar
NavBar
Components:
SessionButtonsContainer + SessionButtons
State: session
Note: All other components are rendered inside of MainPage

Chirps
ChirpIndexContainer + ChirpIndex
Route: /#/dashboard
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
dashboard

ProfileIndexContainer + ChirpIndex
Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)

ChirpShowContainer + ChirpShow
Route: /#/chirps/:chirpId
State: chirps[:id], users[:id]
chirp-show

ChirpFormContainer + ChirpForm
Route: /#/chirps/new and /#/chirps/:chirpId/edit
State:errors.chirpForm
chirp-form

Session
SessionFormContainer + SessionForm
Route: /#/login and /#/signup
State: errors.login
session-form

UsersSearch
UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)
user-search



Chirps
ChirpIndexContainer + ChirpIndex
Route: /#/dashboard
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
dashboard

ProfileIndexContainer + ChirpIndex
Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id]
(same view as dashboard, but with different chirps from the redux store)

ChirpShowContainer + ChirpShow
Route: /#/chirps/:chirpId
State: chirps[:id], users[:id]
chirp-show

ChirpFormContainer + ChirpForm
Route: /#/chirps/new and /#/chirps/:chirpId/edit
State:errors.chirpForm
chirp-form

Session
SessionFormContainer + SessionForm
Route: /#/login and /#/signup
State: errors.login
session-form

UsersSearch
UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)
user-search

