# Installation

In this wiki section you wikll find a detailed installation guide for the GrandMA3 APC20 setup.

If you have any questions or issues, feel free to contact me.

## Software Requirements
### Installing GrandMA3 onPc
If not done already, install the GrandMA3 onPc software.
The offical download can be found [here](https://www.malighting.com/de/downloads/produkt/grandma3/).


Note: This setup was tested with version 1.9.2.2

### Installing Chataigne
We will use the Chataigne software to map the APC's midi signals to OSC messages, which the onPC software can understand.
A special thanks to Stefan Krumm, who made a tutorial series on how to use Chataigne. You can find his detailed guides on his [website](https://stkrumm.de/grandma3-tutorial/).

The offical download can be found [here](https://benjamin.kuperberg.fr/chataigne/en#download).

### Installing LoopMidi
This software by Tobias Erichsen is used to create virtual midi ports.
We need since both Chataigne and the GrandMA3 onPc software need simultanious access to the APC20's midi signals.

The offical download can be found [here](https://www.tobias-erichsen.de/software/loopmidi.html).

### APC20 Initialization Script
The APC20 needs to be initialized before eache use in order to be able to send MIDI signals to control it's leds. 
This can be done by starting Abelton Live. Since this takes quite some time and we don't want to install extra software we won't use, the users in [this forum](https://forum.dmxcontrol-projects.org/index.php?thread/4736-tool-initialisieren-des-akai-apc20-midi-controllers/) have developed a simple java script to help us out. I am using the version by user [tjk](https://forum.dmxcontrol-projects.org/core/index.php?user/1356-tjk/#wall).

The link to the direct download can be found [here](https://forum.dmxcontrol-projects.org/core/index.php?attachment/2631-apcinit-zip/).

Note: For this to work, you need to have Java installed on your system.  To perform the initialization, double click the `.jar` file to execute it.

## Setup
After installing all needed software, we can now start configuring it.

### 1. LoopMidi
Start the LoopMidi software and create a new port by clicking on the small `+` symbol in the bottomright corner. 
After that we can close the window. LoopMidi will still be running in the background. You can access it again through your taskbar.

![Screenshot: LoopMidi config](https://raw.githubusercontent.com/Niyada/grandma3-apc20-setup/master/wiki/installation/loopmidi-configuration.jpg)

### 2. Chataigne
After starting and configuring LoopMidi, the second step is to start Chataigne. Here we choose witch control elements control witch features of the GrandMA3 onPc software.

> **Note:** The Mapping for the LED feedback must be done in the lua script

For more information on this step I again refer to Stefan Krumm's [website](https://stkrumm.de/grandma3-tutorial/) and video tutorial series.

#### 2.1. Installing the GrandMA3 Community Module
Go to `File > Community Modules Manager`. A new window will open (in the `Inspector` tab). Search for `grandMA3`, expand it and click on `Install`.

> **Note:** Here you can also update the module to it's latest version.

#### 2.2. Importing the Chataigne Project

After that go to `File > Open` and open the provided Chataigne Project File `chataigne-grandma3-apc20-mapping.noisette`.

#### 2.3. Configuring the `MIDI` Module
Make sure that there are two Modules listet in the `Modules` tab. One called `MIDI` and one called `grandMA3`. 
In the `MIDI` input Module you should see the following Devices:
- Input Device : `AKAI APC20`
- Output Device : `LoopMIDI Port`

If you now press buttons or move faders you should see the corresponding values change in the window labeled `State` in the `State Machine` view.

Note that the provided Chataigne Project File currently only maps the following control surfaces:
- [x] All 5 x 8 Buttons in section labled `CLIP LAUNCH`
- [x] All 8 Faders labeld `1` through `8`
- [x] The 2 Buttons over each Fader labeled `SOLO/CUE` and `RECORD ARM` _(The Third Button `Activator` is not mapped and currently only used for the LED feedback)_
- [x] The Master Fader labeled `MASTER`

Feel free to add more control surfaces or update the existing ones to match your desired layout.

#### 2.4. Configuring the `grandMA3` Module
In the `grandMA3` Module you will set the `Local Port` under `OSC Input` to `8001`.
Under `OSC Output` you will tick the `Local` checkbox and set the `Local Port` to `8000`.

![Screenshot: Chataigne GrandMA3 Plugin configuration](https://raw.githubusercontent.com/Niyada/grandma3-apc20-setup/master/wiki/installation/chataigne_grandma3-module-settings.jpg)

### 3. Configuring GrandMA3 onPc

#### 3.1. Configure OSC for Chataigne
After starting the GrandMA3 onPc software, we need to configure it to receive OSC messages from Chataigne. To do this, go to `Menu > In & Out > OSC`.

At the top set the `Preferred IP` to `127.0.0.1/8`, the `Interface` to `Loopback Pseudo-Interface 1 (127.0.0.1)` and enable both `Enable Input` and `Enable Output`.

Click on `Insert new OSCData` data and set the following values:
- **`Destination IP` : `127.0.0.1`**
- `Mode` : `UDP`
- **`Port` : `8000`**
- `DataPool` : `DataPool`
- `Page` : `Page`
- `Fader` : `Fader`
- `Executor Knob` : `Encoder`
- `Key` : `Key`
- `Fader Range` : `100`
- **`Recieve` : `Yes`**
- **`Send` : `Yes`**
- **`Recieve Command` : `Yes`**
- **`Send Command` : `Yes`**
- `Echo Input` : `Yes`
- `Echo Output` : `Yes`

![Screenshot: GrandMA3 OSC Settings](https://raw.githubusercontent.com/Niyada/grandma3-apc20-setup/master/wiki/installation/gma3_settings-in-out-osc.jpg)

#### 3.2. Configure MIDI for LED Feedback
To enable the LED feedback, we need to configure the APC20 as a MIDI Output device in the GrandMA3 onPc software.
Go to `Menu > Settings > OnPc Settings`.

Disable the `MIDI via onPC command wing` button and setup the following:

- `MIDI In Device` : `loopMIDI Port`
- `MIDI Out Device` : `AKAI APC20`

![Screenshot: GrandMA3 onPc Settings](https://raw.githubusercontent.com/Niyada/grandma3-apc20-setup/master/wiki/installation/gma3_settings-onpc-settings.jpg)

#### 3.3. Importing the LED Feedback Plugin
To enable the LED feedback, we need to import the provided plugin. You can find it in the `plugin` folder of this repository.
Put the folder named `apc20-led-feedback` in the `plugins` folder of your GrandMA3 onPc installation.
The Path should look something like this: `C:\ProgramData\MALighting Technology\gma3_1.9.2\shared\resouce\lib_plugins`.

After that add a new plugin pool. Right click an empty slot to edit it. Click on `Insert new ComponentLua` and hit `Import`. You should see the copied `apc20-led-feedback` in the list. Select it and import it.

Alternatively you can also hit `Edit` instead of `Import` and copy the content of the `apc20-led-feedback.lua` file into the editor.

To start the plugin, click on the pool item. To stop it, hit the `Off` key select it again.

Test the LED feedback by assigning a sequence to a Fader Executor (`1.201` through `1.208`). The corresponding LED should light up.

#### 3.4 Setting up the 'ExecButtons` View
![Screenshot: GrandMA3 ExecButton View](https://raw.githubusercontent.com/Niyada/grandma3-apc20-setup/master/wiki/installation/gma3_exec-button-view.jpg)
This view represents the button Grid of the APC20. If you have a look at the [Mapping Section](https://github.com/Niyada/grandma3-apc20-setup/wiki/Mapping) you will see that the mapping represents this view.

To Build the View will need to add 3 `Playbacks` Pools stacked on top of each other. I used the following settings for each of these 3 Pools:
##### Playbacks 1
```
Row 400   : enabled
Row 300   : enabled
Row 200   : disabled
Row 100   : disabled
Labels    : enabled
Executors : disabled
Page      : <Page 1>
Wing ID   : Wing1
#Sections : 2
```
##### Playbacks 2
```
Row 400   : enabled
Row 300   : enabled
Row 200   : disabled
Row 100   : disabled
Labels    : enabled
Executors : disabled
Page      : <Page 1>
Wing ID   : Wing2
#Sections : 2
```
##### Playbacks 3
```
Row 400   : enabled
Row 300   : disabled
Row 200   : disabled
Row 100   : disabled
Labels    : enabled
Executors : disabled
Page      : <Page 1>
Wing ID   : Wing3
#Sections : 2
```