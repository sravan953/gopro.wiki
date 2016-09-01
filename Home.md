# GoPro Gateway | P2PSP

- [Here](https://github.com/sravan953/gopro/wiki/GSoC) is my GSoC checklist.
- [Library](https://github.com/sravan953/gopro/tree/master/FFmpegLibrary)([wiki](https://github.com/sravan953/gopro/wiki/FFmpeg-Library)) used is derived from [Ffmpeg-android-java](https://github.com/WritingMinds/ffmpeg-android-java) , authored by [hiteshsondhi88](https://github.com/hiteshsondhi88).  

## CONTRIBUTING
Fork and PR!

## DEVICES
#### ANDROID:
- Works only on ARMv7/ARMv8a devices
- Tested on Nexus 6
- If your device isn't supported, read [this](https://github.com/sravan953/gopro/wiki/Guide-to-building-FFmpeg) doc about compiling ffmpeg binaries yourself!

#### ACTION CAMS:
| Device | Status|
|:------:|:-----:|
GoPro Hero 4 Silver | Tested, Works
GoPro Hero 4 Black | Should work
SJCAM | Not working, [separate branch](https://github.com/sravan953/gopro/tree/SJCAM_support)

## RUNNING THE APP
1. Enable WiFi and high speed cellular on your Android device.
2. Pair your Android device to your GoPro.
3. Open the app. Configure your [YouTube](https://github.com/sravan953/gopro/wiki/Streaming-to-YouTube)/[Facebook](https://github.com/sravan953/gopro/wiki/Streaming-to-Facebook) streaming options in the Settings screen.
4. Upload!

## GETTING THE CODE
[Clone, compile](#compiling-on-android-studio) and run the app! [Official docs](https://developer.android.com/studio/intro/migrate.html#import_projects_to_android_studio) about importing a project in Android Studio.

## COMPILING ON ANDROID STUDIO
1. Clone repo.
2. Open Android Studio.
3. `Open an existing Android Studio project` > `gopro`
4. `Build` > `Rebuild project`
5. `Run`

![](https://github.com/sravan953/gopro/blob/master/Docs/android_studio_compile.gif)

## ISSUES
1. App crashes on dual SIM phones.
2. App does not work on VoLTE networks.
