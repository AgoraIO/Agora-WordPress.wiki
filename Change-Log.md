### Version 3.0.0 ###
Adds new features, exposes more customizations, and resolves some issues.
  - Channel Admin user
  - Embed cloud recordings using shortcodes
  - Option to enable pre-call/device-test view
  - Floating or Grid layout option per channel
  - Color customizations for all UI elements
  - Cloud recording settings for individual or composite recordings
  - Option to limit # of "hosts" within a communication channel (non-user specific)
  - Set an Admin Host to allow for moderator controls within a channel
  - Improved handling for browser "auto-play" policies
  - Auto-mute mic/audio on channel start
  - Chat now supports sending and receiving files (limited to .jpg, .jpeg, .gif, .png, .bmp, .svg, .tiff, .aif, .cda, .mid, .midi, .mp3, .mpa, .ogg, .wav, .wma, .mp4, .mov, .mpeg, .mkv, .7z, .arj, .deb, .pkg, .rar, .rpm, .targz, .z, .zip, .pdf, .csv, .log, .json, .doc, .docx, .rtf, .tex, .txt, .wpd , .odt,x.ls, .xlsx, .key, .odp, .pps, .ppt, .pptx file types)
  - Resolves issues: [44](https://github.com/AgoraIO/Agora-WordPress/issues/44), [53](https://github.com/AgoraIO/Agora-WordPress/issues/53) , [55](https://github.com/AgoraIO/Agora-WordPress/issues/55), [62](https://github.com/AgoraIO/Agora-WordPress/issues/62), [66](https://github.com/AgoraIO/Agora-WordPress/issues/66)  , [94](https://github.com/AgoraIO/Agora-WordPress/issues/94), [101](https://github.com/AgoraIO/Agora-WordPress/issues/101) , [103](https://github.com/AgoraIO/Agora-WordPress/issues/103)


### Version 2.0.9 ###
Resolves an issue with the UI for channels containing more than 9 streams.

### Version 2.0.8 ###
Resolves an issue in full screen templates with RTM not loading in the correct order. 

### Version 2.0.7 ###
Resolves issues with Screen Share (#95 , #96). Resolved an issue with black boxes (#91). Resolves CSS issue causing audience button to be hidden.
- [91](https://github.com/AgoraIO/Agora-WordPress/issues/91) 
- [95](https://github.com/AgoraIO/Agora-WordPress/issues/95) 
- [96](https://github.com/AgoraIO/Agora-WordPress/issues/96) 

### Version 2.0.6 ###
Adds a patch for autoplay policy issues. When remote user joins, if browser autoplay policy blocks video with audio playback, the video will play without audio and the mute icon will appear. The user will need to click each remote video to enable the audio. The requirement for clicking each stream is to support Safari which has the strictest autoplay policy.
- [85](https://github.com/AgoraIO/Agora-WordPress/issues/85) 
- [92](https://github.com/AgoraIO/Agora-WordPress/pull/92) 

### Version 2.0.5 ###
Resolves an audi issue in broadcast mode. Adds a  "wait" time before total disconnecting Audience viewers, waits 10 seconds for broadcaster to reconnect before ending the broadcast.
- [85](https://github.com/AgoraIO/Agora-WordPress/issues/85) 
- [87](https://github.com/AgoraIO/Agora-WordPress/pull/87) 

### Version 2.0.4 ###
Resolves an issue with certain frameworks not enquing the RTC SDK correctly in audience client.
- [87](https://github.com/AgoraIO/Agora-WordPress/pull/87) 

### Version 2.0.3 ###
Resolves an issue with certain frameworks not enquing the RTM SDK correctly in full screen template. 
- [84](https://github.com/AgoraIO/Agora-WordPress/pull/84)

### Version 2.0.2 ### 
Resolves an issue with certain frameworks not enquing the RTM SDK correctly. 
- [82](https://github.com/AgoraIO/Agora-WordPress/pull/82)

### Version 2.0.1 ### 
[Patch] fixes a broken image links in the prompt messages when user denies camera/mic permissions.

### Version 2.0.0 ###
Updated with a new UI, improved screen sharing, multi-host broadcasts, real-time chat, and other features/improvements.
- [47](https://github.com/AgoraIO/Agora-WordPress/issues/47) 
- [48](https://github.com/AgoraIO/Agora-WordPress/issues/48) 
- [49](https://github.com/AgoraIO/Agora-WordPress/issues/49) 
- [50](https://github.com/AgoraIO/Agora-WordPress/issues/50) 
- [62](https://github.com/AgoraIO/Agora-WordPress/issues/62) 
- [63](https://github.com/AgoraIO/Agora-WordPress/issues/63) 
- [65](https://github.com/AgoraIO/Agora-WordPress/issues/65) 
- [66](https://github.com/AgoraIO/Agora-WordPress/issues/66) 
- [67](https://github.com/AgoraIO/Agora-WordPress/issues/67) 
- [71](https://github.com/AgoraIO/Agora-WordPress/issues/71)

### Version 1.6.2 ###
Updated to resolves issues with with screen sharing in Chrome browser. Resolves issue with injected stream not displaying in broadcast channel. Release resolves issues:
- [42](https://github.com/AgoraIO/Agora-Word-Press/issues/42) 
- [60](https://github.com/AgoraIO/Agora-Word-Press/issues/60) 

### Version 1.5.2 ###
Updated to resolves issues with saving Agora Settings created by previous hotfix. Release resolves issues:
- [52](https://github.com/AgoraIO/Agora-Word-Press/issues/52) 

### Version 1.5.1 ###
Updated to resolves issues with saving Agora Settings. Release resolves issues:
- [52](https://github.com/AgoraIO/Agora-Word-Press/issues/52) 

### 1.5 ###
Updated to resolves issues with saving Agora Settings that are caused by plugin conflicts. Fixed grammer error. Release resolves issues:
- [43](https://github.com/AgoraIO/Agora-Word-Press/issues/43) 
- [52](https://github.com/AgoraIO/Agora-Word-Press/issues/52) 

### 1.4 ###
Updated to Agora WebSDK v3.0.2, fixed a patch for uid's.

### 1.3.0 ###
Hotfix - patch to fix audience uid issue, where the audience uid in joinChannel did not match uid in token. 

### 1.2.0 ###
Hotfix - patch to fix ui button issue caused by UTILS naming collision. 

### 1.1.0 ###
Hotfix - for environments where js global scope is limited to local file. Cleaned up some duplicate functions and ensure explicitly control scope.

### 1.0.0 ###
* First version of this plugin.