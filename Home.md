# MvvmCross Extensions

Set of libraries that extend the awesome [MvvmCross](http://mvvmcross.com/) framework.
It contains base classes for views and viewmodels, specific platform controls, plugins and samples.
This is an ongoing project and every help/suggestion is welcome :)

## Current Version Info
- MvxExtensions: **6.1.0**
	- MvvmCross: **6.2.0**
	- Android API: **27 (8.1 Oreo)**
	- Xamarin Android Support Libraries: **27.0.2.1**

## Changelog
- **2018/10/28 - v6.1.0**
  - Major refactoring of Plugin.Storage, including the separation into 2 interfaces:
    - IStoragePlugin
    - IStorageEncryptionPlugin
  - Basic iOS support including:
    - Plugin.Storage
    - Core features
      - ViewControllerBase and TableViewControllerBase
      - Loading Overlay
      - iOSSetup, iOSPresenter and ApplicationDelegate
    - Samples for Notifications, Navigation and Storage 
- **2018/09/30 - v6.0.2**
  - Added binding target for base controls (Android)
  - Added `NumericEditText` and `DecimalEditText`
- **2018/09/28 - v6.0.1**
  - Applied automatic deployment
  - Improved nuget package information
- **2018/09/27 - v6.0.0**
  - Reset major version to 6 to pair with Mvx version
  - Continuation of the code port for .NetStandard and support for Mvx 6+
  - Updated Mvx nuget packages to version 6.2.0
- **2018 - v5.0.0** .NetStandard support
  - Beginning the code port for .NetStandard and support for Mvx 6
- **2016/12/02 - v4.4.0** Full revamp in progress
  - Updated all nuget packages
  - Changed project name to *MvvmCross-Extensions* and the namespace to *MvxExtensions*
  - Refactorization of the entire project
- **2015/09/22** Major updates in all projects:
  - Updated all nuget packages
  - Added async support
  - Removed strong reference events from ViewModel
  - Added new features in all modules (see description for more details)
- **2014/04/14** First version of the utilities.
 
## Future Releases
- Add further functionality for Android platform (controls, bindings, plugins, etc...)
- Continue to ddd support for iOS
- Pass some of the functionality to the code base of MvvmCross (after discussion and approval from MvvmCross moderators)