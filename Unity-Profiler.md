## Reference
* http://docs.unity3d.com/Manual/Profiler.html
 
## Webplayer
### Attach Unity Profiler
* Check the Development Build checkbox in Unity's Build Settings dialog and also open the Profiler windows before starting the Build.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/image2015-1-12%2015-40-35.png)

* When the game is running is the webplayer, make sure that Release Channel is set to Development. Alt+right click on the web player to open the release channel selection menu.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/webplayer_profile_release_channel.png)

Select OSXWebPlayer(YOUR COMPUTER NAME) or WindowsWebPlayer(YOUR COMPUTER NAME) as appropriate from the Profiler Window's Active Profiler drop-down menu.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/webplayer_profile_active_profiler.png)
 
 
## iOS
### Attach Unity Profiler
* Connect your iOS device to your WiFi network (local/adhoc WiFi network is used by profiler to send profiling data from device to the Unity Editor.)
* Check "Autoconnect Profiler" checkbox in Unity's build settings dialog.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/image2015-1-12%2016-6-18.png)

* Attach your device to your Mac via cable and hit "Build & Run" in Unity Editor.
* When app launches on device open profiler window in Unity Editor.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/webplayer_profile_active_profiler.png)

 
## Internal Profiler
* Build로 생성된 Xcode 프로젝트의 iPhone_Profiler.h 파일의 ENABLE_INTERNAL_PROFILER 수치를 1로 지정
* 프로젝트 Build & Run
 

## Android
### Attach Unity Profiler
* For WiFi profiling
  * Make sure to disable Mobile Data on your Android device.
  * Connect your Android device to your WiFi network.
  * Check the "Autoconnect Profiler" checkbox in Unity's build settings dialog.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/image2015-1-13%208-47-49.png)
  * Attach your device to your Mac/PC via cable and hit "Build & Run" in Unity Editor.
  * When the app launches on the device, open the profiler window in Unity Editor.
  * If the Unity Editor fails to autoconnect to the device, select the appropriate device from the Profiler Window Active Profiler drop down menu.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/webplayer_profile_active_profiler.png)
 
* For ADB profiling
  * Attach your device to your Mac/PC via cable and make sure ADB recognizes the device (i.e. it shows in adb devices list).
  * Check the "Autoconnect Profiler" checkbox in Unity's build settings dialog.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/image2015-1-13%208-47-49.png)
  * When the app launches on the device, open the profiler window in Unity Editor.
  * Select then AndroidProfiler(ADB@127.0.0.1:54999) from then Profiler Window Active Profiler drop down menu.
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/webplayer_profile_active_profiler.png)
 
## Internal Profiler
* Enable "Enable Internal Profiler" in Other Settings
![](https://github.com/zzragida/UnityDocs/blob/master/Unity%20Profiler/android_profile_internal_profiler.png)
* Use logcat