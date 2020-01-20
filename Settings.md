The settings screens are activated by pressing the gear icon at the top right corner of the website, or by pressing the gear icon attached to each camera.

## Global Settings

![Global Settings](https://raw.githubusercontent.com/ajbogh/nMotion/master/wiki_resources/images/Global%20Settings.png)

The Global Settings screen includes the following options:

* **Debug Mode** - Enables side-by-side view of the motion capture view.
* **Motion Overlay** - Displays orange motion events on top of the camera video.
* **Brightness Threshold** - (decimal, default 0.25) - A decimal from 0-1 representing the percentage of brightness required to trigger a motion event. While debug mode is enabled this will display as a bight green area. Black is represented as 0, bright green is represented as 1, varying shades of green are between 0 and 1. 
* **Pixel Score Threshold** - (integer, default 40) - The number of pixels above the brightness threshold required to trigger a motion event. A low number will trigger more events for less motion, while a larger number will require more motion to trigger an event.
* **Min Recording Seconds** - (seconds, default 15) - The minimum number of seconds to record.
* **Max Recording Seconds** - (seconds, default 30) - The maximum number of seconds to record. A new motion event will only start a new recording once the previous recording has finished. Two motion events within the time limit will not trigger another recording until the first recording has finished.
* **Motion Detection Interval** - (milliseconds, default 500) - This is the number of milliseconds between frames that will be compared for motion. A larger number may allow fast moving figures to go past the camera without being recorded, while a number smaller than 500 will require more processing resources from your computer and could block the video from rendering. The speed of the computer will influence this number, as faster CPUs (single threaded performance) can handle smaller numbers, while slower computers will require the default or higher. This number also affects the brightness threshold as there will be less motion between pixels when the number is smaller, so the smaller this number is then the smaller the brightness threshold or pixel score threshold must be.
* **Recording Path** - (default ./recordings) - An absolute or relative path to a folder on the server. This path can be a folder within the project directory (relative, using `./some-path`, such as `./recordings`), or an absolute path to a folder in a different directory, such as `/home/user/Security Cameras`, or to another mounted drive, such as `/mnt/[some-uuid]/Security Cameras`. Since this path comes from the server and not the user's computer, it cannot be provided with a file browser window, so please copy and paste the path or manually type it in. If the path cannot be found then the system will default to `./recordings`.

![Camera Settings](https://raw.githubusercontent.com/ajbogh/nMotion/master/wiki_resources/images/Camera%20Settings.png)