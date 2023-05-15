# Customizing
## LED Midi Feedback Plugin
In this section I will explain how you can customize the LED Feedback.

### Delay
The `delay` variable represents the wait time in between each check and update iteeration of the code in seconds. A lower delay will result in less latency in the feedback. Therfore the ressource usage by the script rises witch **may cause performance issues**. You *can* set the delay as low as `0.0` seconds.

***
***BUT REMEMBER: Running your lights is more important that a qick LED feedback!***
***
So don't waste to much computation time on the script by setting the delay accordingly.

### Customize LED Mapping
In the provided code you will find a section labeled `Configuration`. There we define an object called `execMapping`. It follows the following Syntax:
```lua
local execMapping = {
   [NumberOfExecutor] = { midiChannel, midiNoteValue },
   ...
}
```
The following line maps the executor `1.101` to The Midi Note `48` on Channel `1`. That means, if executor `1.101` has an object assigned, the corresponding Button on the APC lights up.
```lua
[101] = { 1, 48 }
```

**Note:** To find out the Midi Channel and Midi Note of a control surface can do the following:
- have a look into the `System Monitor` in GrandMA3 and press the desired button. In the console you will see a message telling you channel and note. It'll look like this `OnMidiNote sendSessionSlot=31 channel=6 pressed=1 note=55 velo=127 offset=0`. The values of interest are `channel` and `note`.
- Another way is to take a look into the `Logger` in Chataigne. You will have to enable `Log Incoming` and/or `Log Outcoming` in the Midi Module. In the logger a message produced by pressing might look like this: `Send Note On, channel : 1, note : F2 (pitch : 53), velocity : 0`. The values of interest are `channel` and `pitch`

### Customizing LED colors
The function `assObjTyoe2Velocity` determines witch velocity value will be send to the APC, which determines the color of the LED.
The following velocity values map to the following light patterns:
```lua
local velocity = {
    OFF          = 0,
    GREEN        = 1,
    GREEN_FLASH  = 2,
    RED          = 3,
    RED_FLASH    = 4,
    ORANGE       = 5,
    ORANGE_FLASH = 6,
}
```
The provided setup will result in the following color feedback:
- Executors that are `inactive` assigned with a Sequence : `GLOW ORANGE`
- Executors that are `active`   assigned with a Sequence : `FLASH ORANGE`
- Executors that are `inactive` assigned with anything but a Sequence : `GLOW GREEN`
- Executors that are `active`   assigned with anything but a Sequence : `FLASH GREEN`
- Executors that are `active`   with it's `key` set to `Flash` : `GLOW RED`