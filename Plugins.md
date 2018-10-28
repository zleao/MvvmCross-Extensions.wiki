# Plugins
Standalone plugins that can be used directly with MvvmCross. Take a look at the [samples](https://github.com/zleao/MvvmCross-Extensions/tree/master/Samples) to get more information about the usage.

## Device
Provides several device information such as: Manufacturer, Model, Brand, Camera support, id and others.
- **Droid**: Future release...
- **iOS**: Future release...

## Logger
It provides simple file logging mechanism. It also provides methods to log execution times. This plugins is dependent of the storage plugin to save information to files.
- **Droid**: Implemented
- **iOS**: Future release...

## Notification
Plugin inspired in the Messenger plugin of the MvvmCross framework. It provides OneWay and TwoWay message notification capabilities. Is also provides Background and UI message subscription.
Also added support for delayed notifications. Useful to be used in the resume of views.

## Storage
Plugin inspired in the File plugin of MvvmCross framework. I provides writing and reading to files. It's possible to define the area where to store the file. The major upgrade of this plugin, is the ability to write/read encrypted files. It can encrypt files as one entire block, or it can add encrypted lines as needed. This second option is very useful, for example, to create encrypted log files.
- **Droid**: Implemented 
- **iOS**: Implemented