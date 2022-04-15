All notable changes to this project will be documented in this file. To update to the latest version in a Cocoa pods project, kindly run the following command to update to the latest version. 
 
```
$pod update
``` 

 
The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/). 

## [0.2.0 - rc.1] - 2022-04-15
### Changed
- Logical changes under the hood. Chat loads only after internal state is ready. 
- Does not depend on query params to configure with livechat application
### Fixed 
- Navigation bar issue
### Deprecated
- API startChat is no longer supported. The conversation starts once the navigation controller is presented. 
