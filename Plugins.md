# Plugins

## Device
Provides several device information such as: Manufacturer, Model, Brand, Camera support, id and others. See sample for more information
- **Droid**: Implemented 
- **iOS**: In the roadmap

## Logger
It provides simple file logging mechanism. It also provides methods to log execution times. This plugins is dependant of the storage plugin to save information to files.
- **Droid**: Implemented
- **iOS**: In the roadmap

## Notification
Plugin inspired in the Messenger plugin of the MvvmCross framework. It provides OneWay and TwoWay message notification capabilities. Is also provides Background and UI message subscription.
Also added support for delayed notifications. Useful to be used in the resume of views... (See samples for more info)

## Storage
Plugin inspired in the File plugin of MvvmCross framework. I provides writing and reading to files. It's possible to define the area where to store de file. The major upgrade of this plugin, is the ability to write/read encrypted files. It can encrypt files as one entire block, or it can add encrypted lines as needed. This second option is very usefull, for example, to create encrypted log files.
- **Droid**: Implemented 
- **iOS**: In the roadmap