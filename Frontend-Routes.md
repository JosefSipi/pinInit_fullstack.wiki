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
      * `githubLink`
      * `linkedinLink`

#### If logged in:
* `/`
  * `CreatePinButton`
  * `HelpButton`
  * `HeaderBar`
    * `HomeButton`
    * `TodayButton`
    * `SearchBar`
      * `SearchOptionButton`
        * `AllPinsOp`
        * `Videos`
        * `People`
        * `Boards`
        * `YourPins`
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
          * `/settings/notifications`
          * `/settings/privacy`
          * `/settings/security`
          * `/settings/apps`
      * `ConvertToBusinessButton`
      * `SettingsButton`
      * `TuneYourHomeFeedButton`
      * `InstallTheChromeAppButton`
      * `GetHelpButton`
      * `SeeTermsAndPrivacyButton`
      * `LogOutButton`

* `/close-account`
  * `BackButton`
  * `SomeUserInfo`
  * `ContinueButton`
        * `EditProfile`

* `/today`
  * `DilyInspirationContent`

* `/user/:userId`
  * `usersInfo`
  * `MessageButton` - if not current user and if current user is following user
  * `FollowButton` - only if not current user, will be black and read "following" if following, will read "follow" and be red if not
  * `CreatedPinsBoardDropDown` - if current user
     * `CreatedBoardsButton`
     * `CreatedPinsButton`
  * `SortBoardDropdown` - if current user
  * `ProfileButton` - if not current user
    * `BlockButton`
    * `ReportButton`
  * `ShareButtonDropDown`
  * `EditProfileButton` - link to `/settings/edit-profile` - if current user

* `/user/:userId/:boardId`
  * `userInfo` - avatar, first and last name
  * `numFollower` - total follows of this board
  * `shareButton` - share dropdown
  * `allBoardPins` 

* `/pins/pinId`
  * `pinInfo`
  * `commentsTab`
  * `photosTab`
  * `saveButton`
  * `boardDropdown` - current users boards to which they can save the pin

