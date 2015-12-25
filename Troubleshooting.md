## What's in the terminal output?
* Open AndroidTool
* Go to Tools > Terminal output
* Try your task again
* Look at the terminal output window
* Paste it into your issue report

## Does manual screen capturing work?
### Screenshots
* Open terminal on your mac and run these commands
```bash
~/Applications/AndroidTool.app/Contents/Resources/adb  shell screencap /sdcard/screen.png
~/Applications/AndroidTool.app/Contents/Resources/adb pull /sdcard/screen.png
```

### Screen recordings from Android phones and tablets
* Open terminal on your mac and run these commands

```bash
~/Applications/AndroidTool.app/Contents/Resources/adb shell screenrecord --verbose /sdcard/demo.mp4
(press Ctrl-C to stop)
~/Applications/AndroidTool.app/Contents/Resources/adb pull /sdcard/demo.mp4
```
Please note that recordings are <a href="https://android.googlesource.com/platform/frameworks/av/+/lollipop-release/cmds/screenrecord/screenrecord.cpp">limited to 3 minutes</a> by the Android framework
### Screen recordings from Android Wear
* Open terminal on your mac and run these commands

```bash
~/Applications/AndroidTool.app/Contents/Resources/adb shell screenrecord --o raw-frames /sdcard/test.raw
~/Applications/AndroidTool.app/Contents/Resources/adb shell screenrecord --size 320x320 --o raw-frames /sdcard/test.raw
~/Applications/AndroidTool.app/Contents/Resources/adb pull /sdcard/test.raw
ffmpeg -f rawvideo -vcodec rawvideo -s 320x320 -pix_fmt rgb24 -r 10 -i test.raw  -an -c:v libx264 -filter:v -vf "format=fps=10,yuv420p" test.mp4
```
Thanks, <a href="http://www.tinmith.net/wayne/blog/2014/08/android-wear-screenrecord.htm">Wayne</a>
