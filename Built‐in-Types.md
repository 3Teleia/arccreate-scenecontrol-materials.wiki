When you open a project in ArcCreate and click on the Events tab, you usually see something like this:

![menu](https://github.com/user-attachments/assets/0b69ec4c-d0a2-4e0f-9a13-44cae21adc65)

Let's break it down part by part:

The **Group section** lists all of the chart's timing groups (TGs). The highlighted one is the currently selected group for event editing. To highlight a new group you simply click the group in the list.

The **Events section** lets you see the chart's Timing, Camera and Scene(control) events. The Scene subsection contains multiple other things:
* "Generate EmmyLua" button - pressing this creates a .vscode folder in the project folder that contains a special .lua file that is used by the [VS Code EmmyLua extension](https://marketplace.visualstudio.com/items?itemName=tangzx.emmylua) to provide extra auto-completion while writing custom SC in VS Code. It is not necessary, but can be helpful.
* Dropdown containing all of the scenecontrol event types available in the current project - in a normal chart these are just the 5 built-in types.
* List of all the events of the selected type **in the currently selected TG**. Some types may interact with the specific note group that they are used in, so it is important to keep track of it. It isn't a bad idea to put all "global" scenecontrol types into a single TG to reduce clutter and make less mistakes.
* Reload button - pressing this reloads all of the scenecontrol in the chart. Simply editing or adding new events will not automatically reflect the changes in the chart immediately (unless you tick the "Reload automatically" checkbox" which I wouldn't recommend).

## The scenecontrol() command
After adding a new scenecontrol event via the editor, open the chart's .aff file in your text editor and you'll see something like this in there:
`scenecontrol(12500,groupalpha,1000,255);`

This is a scenecontrol event and this is how all of the SC types that are editable within the editor are saved in the chart file.
![event](https://github.com/user-attachments/assets/d2bcceb8-2d13-4a64-bd94-d65a1c301354)

The first two arguments/values are always the same thing:
1. The first number is the start timing of the event, kind of like the timing of a normal tap note. The event in the example starts at 12500ms.
2. The string right after is the type of the SC event, in the example the event is of the built-in groupalpha type.

After these two fields, there may be any number of additional arguments (including none). The one in the example has 2 arguments - a duration of 1000ms and an alpha value of 255. Any string/text arguments must be surrounded by quotation marks **in the chart file**, but in the editor they can be written as normal text as the editor handles that automatically when saving the event to the chart file (none of the built-in types use text as arguments, but this is good to know for later when making your own SC types).

## The built-in scenecontrol types
### hidegroup
`scenecontrol(t,hidegroup,UNUSED,hide);`

**Immediately** hides the group **that the event is in** at the specified timing, if `hide` is set to 1. 

`scenecontrol(10000,groupalpha,0,1);` will instantly make the notes in the group disappear at the 10000ms mark.

Unhides (shows) the group if `hide` is set to 0.

`scenecontrol(15000,groupalpha,0,0);` will instantly make the notes in the group appear at 15000ms.

`UNUSED` is as the name suggests not used at all, just leave it at 0. It is there because of the Arcaea counterpart of the same SC event.

### groupalpha
`scenecontrol(t,groupalpha,duration,alpha);`

Changes the opacity of the group that it is in to `alpha` in `duration` ms, starting from the event timing `t`. `alpha` is like any other color alpha value, so it ranges from 0 to 255. An alpha value of 0 means that the group will be completely transparent, a value of 255 means the group will be completely visible at the end of the duration.

`scenecontrol(20000,groupalpha,3000,0);` will make the group linearly fade to 0 alpha from 20000ms to 20000+3000ms - at 20000ms the group will still be fully visible, at 20000+1500ms it will be half transparent (alpha=128) and at 20000+3000ms it will be fully transparent.

`scenecontrol(24000,groupalpha,4000,255);` will do the same thing in reverse, (assuming this event is after the previous example) the group will linearly fade in from 0 alpha and appear fully visible at 24000+4000ms.

groupalpha and hidegroup is **not** compatible, the difference is that hidegroup is like a switch that toggles whether the notes in the group get rendered by the game, but groupalpha just modifies the color of the notes in the group. Both of these affect different values of the group that will be covered in a later section.

### enwidencamera
`scenecontrol(t,enwidencamera,duration,toggle);`

Moves the camera and sky input line to the necessary position for 6 lane gameplay (as seen in Arcaea's Pentiment, Testify, Arcana Eden charts) in `duration` ms. When `toggle` is set to 1, the camera will move to the 6 lane position, when `toggle` is set to 0 it will move back to the usual 4 lane position.

### enwidenlanes
`scenecontrol(t,enwidenlanes,duration,toggle);`

Extends the usually not visible extra lanes for 6 lane gameplay in `duration` ms. `toggle` is the same as for enwidencamera, 1 means the lanes will be turned on, 0 means the lanes will be turned off by the event.

Neither enwidencamera nor enwidenlanes affect a specific TG, so they can be in any group.

### trackdisplay
`scenecontrol(t,trackdisplay,duration,alpha);`

Almost the same as groupalpha but for the track instead of the notes, so it doesn't matter which group this event is in. Additionally, when going below 255 alpha, a special darkening effect will be applied to the background to make the notes more visible while the track is not fully visible.