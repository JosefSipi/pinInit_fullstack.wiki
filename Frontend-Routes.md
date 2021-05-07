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
      * `/settings`
        * `EditProfileButton`
        * `AccountSettingButton`
          * `/settings/account-settings`
            * `PrefilledEmailForm`
            * `EditPasswordForm`
            * `ChangePasswordButton`
            * `Country/RegionDropdown`
            * `LanguageDropDown`
            * `GenderRadioButtons`
            * `CreateAccountButton`
            * `ConvertAccountButton`
            * `DeactivateAccountButton`
            * `DeleteAccountButton`
          * `HomeFeedTunerButton`
            * `/settings/edit`
          * `/settings/claim`
          * `/settings/notifications
          * `/settings/privacy
          * `/settings/security
          * `/settings/apps
* `/close-account`
  * `BackButton`
  * `SomeUserInfo`
  * `ContinueButton`



        * `EditProfile`
        * ``
* `/today`
  * `DilyInspirationContent`
* `/user`
  * `userInfo`
  * `userBoards`
