# Changelog

## 1.4.7

### Fixed
- Error in SystemController checking for snap package and virtual machine ([#36](https://github.com/zomtec2311/admincockpit/issues/36)) @j0inty
- RuntimeException error in MyService

## 1.4.6

### Fixed
- **l10n:** Language files for nl updated ([#32](https://github.com/zomtec2311/admincockpit/pull/32)) @sulzlep

## 1.4.5

### Fixed
- Fix Polish placeholders in pl.json/pl.js ([#30](https://github.com/zomtec2311/admincockpit/pull/30)) @jacekskorupka-bot
- some code cleanup

### Added
- additional settings

### Changed
- **l10n:** Language files extended by additional phrases

## 1.4.4

### Fixed
- Edit User: check if displayname already exists

### Changed
- AdminCockpit settings pushed from the bottom to the top for better overview
- AdminCockpit settings changed from NcAppNavigationSettings to modal
- Personal and administration settings from navigation foldable and unfoldable
- Group navigation items: displayname, number of users and actions were rearranged for clarity

### Added
- new settings
- l10n: language files supplemented with new phrases

## 1.4.3

### Changed
- Icons for status display enabled/deactivated
- View of pagination

### Added
- New user: Check whether the desired display name already exists
- User editing: Check whether the desired display name already exists
- Added first App parameter. This parameter allows you to set how many users should be displayed per side view.
- l10n: language files supplemented with new phrases

## 1.4.2

### Changed
- Replaced icons for actions with NcActions
- Method for page viewing of individual user groups has changed
- User Account Editing: A field has been replaced by NcSelect with NcSelectUsers
- Faster access to changed user and account data

### Added
- New feature to search for users
- filter by activated/deactivated user
- activate / deactivate user
- pagination
- l10n: language files supplemented with new phrases

## 1.4.1

### Changed
- displaying display names for users instead of user ids
- displaying display names for groups instead of group ids within NcSelect

### Fixed
- Bug fixed select field for manager-ids
- in the selection of manager, the own account no longer appears and a mutual link is no longer possible
- selection of administrated groups fixed

### Added
- l10n: language files supplemented with new phrases

## 1.4.0

### Changed
- displaying display names for groups instead of group ids ([#24](https://github.com/zomtec2311/admincockpit/issues/24)) @XandXor81

### Added
- new feature: renaming groups possible

## 1.3.9

### Changed
- Replaced NavigationManager registration with XML navigation due routing problems

## 1.3.8

### Changed
- Replaced XML navigation with NavigationManager registration

## 1.3.7

### Fixed
- NC >= 34: AdminCockpit was displayed in the top menu for non-administrators

## 1.3.6

### Fixed
- css conflict in Nextcloud 35

## 1.3.5

### Added
- Nextcloud 35 compatibility

## 1.3.4

### Fixed
- Personal and Administration settings icon css issue in dark mode ([#21](https://github.com/zomtec2311/admincockpit/issues/21)) @i11info

### Added
- display current app store at dashboard widget

## 1.3.3

### Fixed
- Error docker check on shared webhosting ([#19](https://github.com/zomtec2311/admincockpit/issues/19)) @MarcAMicha
- Nextcloud Hub 26 Spring menu css issue ([#20](https://github.com/zomtec2311/admincockpit/issues/20)) @i11info
- Creating a new user with compromised password give no notification ([#18](https://github.com/zomtec2311/admincockpit/issues/18)) @MarcAMicha

## 1.3.2

### Fixed
- Undefined array key 'model1' for some systems ([#16](https://github.com/zomtec2311/admincockpit/issues/16)) @ggwashburn

## 1.3.1

### Changed
- swedish language files new translated by @Leffe64

### Fixed
- bug in editing users for Nextcloud > 32

## 1.3.0

### Added
- Nextcloud 34 compatibility
- display current version at dashboard widget

## 1.2.9

### Fixed
- too long GET request for large number of user accounts ([#12](https://github.com/zomtec2311/admincockpit/issues/12)) @ArmelClo

## 1.2.8

### Added
- checks if direct Nextcloud update is allowed and webupdater is enabled
- direct update possible if allowed

## 1.2.7

### Changed
- view of dashboard widget
- update language files

### Fixed
- getAppInfo returns null  ([#11](https://github.com/zomtec2311/admincockpit/issues/11)) @manymane

## 1.2.6

### Fixed
- Dashbord Widget bug fixed

## 1.2.5

### Changed
- LogCleaner box due to LogCleaner changes

### Added
- Dashboard widget displaying available nextcloud and app updates

## 1.2.3

### Fixed
- some code cleanup due to deprecated methods

## 1.2.2

### Added
-new functions for some information boxes

### Fixed
- some code cleanup

## 1.2.1

### Added
- Information about additional functions


## 1.2.0

### Added
- Information about additional functions

### Fixed
- **l10n:** Correction of Czech translations  ([#9](https://github.com/zomtec2311/admincockpit/issues/9)) @onacilam

### Added
- Information about type of Nextcloud update channel

### Changed
- some css cleanups
- update language files

## 1.1.8

### Fixed
- displayed number of cpu threads was wrong ([#8](https://github.com/zomtec2311/admincockpit/issues/8)) @onacilam

### Added
- new function displaying network informations

### Changed
- update language files

## 1.1.7

### Added
- informations about logfile

### Changed
- update language files

### Fixed
- Additional settings error ([#7](https://github.com/zomtec2311/admincockpit/issues/7)) @onacilam

## 1.1.6

### Added
- New function to detect the type of web server and a possible proxy server

### Changed
- update language files

### Fixed
- some css cleanups

## 1.1.5

### Fixed
- added 'nowrap' to some containers within css file because of unwanted line breaks

### Added
- New function to detect the nextcloud installation method (local, docker etc.)

## 1.1.4

### Added
- loading-spinner appears in navigation as long as it checks for app updates

### Changed
- **l10n:** Correction of Czech translations  ([#5](https://github.com/zomtec2311/admincockpit/issues/5)) @onacilam
- **main.css** Changed width for boxes displaying long paths or words ([#6](https://github.com/zomtec2311/admincockpit/issues/6)) @onacilam

## 1.1.3

### Fixed
- Bugs fixed in "overview" and "system" while deleting duplicates from logfile

## 1.1.2

### Changed
- new features for overview and system

### Fixed
- some code cleanup

## 1.1.1

### Changed
- **l10n:** Critical correction of Russian translations ([#3](https://github.com/zomtec2311/admincockpit/pull/3)) and ([#4](https://github.com/zomtec2311/admincockpit/pull/4)) @drsmoll
- **l10n:** Critical correction of Czech translations  ([#1](https://github.com/zomtec2311/admincockpit/issues/2)) @onacilam

## 1.1.0

### Fixed
- Bug fixed for apps list in Nextcloud 31.x

## 1.0.9

### Fixed
- Bug fixed sending notifications

## 1.0.8

### Fixed
- deprecated method getInstalledApps() exchanged for getEnabledApps()
- check only enabled apps for upgrades

### Added
- LogCleaner integration if installed

## 1.0.7

### Changed
- update language files

### Fixed
- some code changes

## 1.0.6

### Added
- Nextcloud 33 compatibility

## 1.0.5

### Fixed
- Some bugs fixed

### Added
- send notifications to group members

## 1.0.4

### Added
- send notifications to users

## 1.0.3

### Added
- Update button for Apps if update available

## 1.0.2

### Fixed
- fixed undefined array key warnings

### Changed
- App update view

## 1.0.1

### Changed
- **l10n:** Critical correction of French translations  ([#1](https://github.com/zomtec2311/admincockpit/pull/1)) @Jerome-Herbinet

## 1.0.0

### Release
