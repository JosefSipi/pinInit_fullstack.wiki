#### Organization of Frontend Components:
* Root
  * App
    * `[Main Component]`

The following routes will exist with the app component and will render the following components in `[Main Component]` above

#### If not logged in:
* `/`
  * `SplashContent`
    * `NavHeader` 
      * `LoginHeader`
      * `SignUp Button`
      * `AboutLink`
      * `BusinessLink`
      * `BlogLink`

#### If logged in:
* `/`
  * `CreatePinButton`
  * `HelpButton`
  * `HeaderBar`
    * `HomeButton`
    * `TodayButton`
    * `SearchBar`
    * `NotificationButton`
    * `DMButton`
    * `CurrentUserProfileButton`
    * `AccountsDropDown`
      * `/add-account`
        * `CreatNewAccountButton`
* `/today`
  * `DilyInspirationContent`
* `/user`
  * `userInfo`
  * `userBoards`
