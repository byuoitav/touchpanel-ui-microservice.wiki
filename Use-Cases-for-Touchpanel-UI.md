In the current setup, we have many differing use cases that the UI needs to account for.  These use cases are documented here so that we can capture them and share them as additional use cases arise.  

### Current UIs
* Blueberry - Designed for single screen rooms.  Sharing for active classrooms only exists in blueberry.
* Cherry - Multiple screen setup and scales to different sizes.  Recording and Camera Control are only available in Cherry.

**note the availability time for the help request button is hard coded in the JS for the Cherry UI and it is in a Couch document for the Blueberry UI under ui_config/blueberry (lowercase so it is at the end alphabetically)

### Use Cases
1. Standard Rooms (1 display, multiple HDMI inputs)
> * This is the basic standard that is the majority of uses cases
2. Multiple Display Rooms (2-9+ displays, multiple HDMI inputs per display)
> * Cherry UI is the only one capable of handling multiple displays per control processor
> * Blueberry UI can be used but each display needs to have an control processor and sharing used (Not Preferred)
3. Independent Audio Output (Audio Control on Start Screen or on System Use Screen) 
> * Button appears in the bottom right corner of UI that allows for Audio to be controls independent of the system being powered on or off.
> * Configuration for independent Audio Output is located in ui-configuration>ROOM-ID>preset>indepententAudioDevices
```
    {
      "name": "Ballroom C",
      "icon": "tv",
      "displays": [
        "D3"
      ],
      "shareablePresets": [
        "Ballroom A",
        "Ballroom B"
      ],
      "audioDevices": [
        "D3"
      ],
      "inputs": [
        "HDMI7",
        "HDMI8",
        "HDMI9",
        "VIA3",
        "STB3"
      ],
      "independentAudioDevices": [
        "MIC5",
        "MIC6",
        "MICJK7",
        "MICJK8",
        "MICJK9",
        "LIN3"
      ],
      "commands": {}
    }
```
4. Recording Button
> * Designed to appear if system is configured to tell the QSC core to record audio from the room 
> * Built for use cases in the Music Building and the Bell Tower
> * Configuration is in ui-configuration>ROOM-ID>Presets
```
    {
      "name": "ITB 1106",
      "displays": [
        "D1"
      ],
      "icon": "videocam",
      "audioDevices": [
        "D1"
      ],
      "inputs": [
        "PC1",
        "ATV1",
        "HDMI1"
      ],
      "independentAudioDevices": null,
      "recording": {
        "start": "http://localhost:8016/10.5.34.167/ITB1101JACK1/volume/mute",
        "stop": "http://localhost:8016/10.5.34.167/ITB1101JACK1/volume/unmute",
        "maxTime": 120
      }
    }
```
5. SubInputs (Set Top Box or Visionary Solutions) 
> * Designed to bring up a model to show a list of options under an input. 
> * Current use case is for set top boxes.  A set top box input can have multiple streams to pick from and the system will then send the information to the set top box to change streams. 
> * Multiple inputs can be added to visionary solutions rooms as video distribution system of sub inputs. ESC microscopes are setup this way.
> * Configuration found in the UI-Configuration>ROOM-ID>inputConfiguration and the configuration looks like this:
```
{
      "name": "STB1",
      "icon": "airplay",
      "subInputs": [
        {
          "name": "STB1|udp://@239.226.255.9:30120",
          "icon": "airplay",
          "displayname": "CONF 2254"
        },
        {
          "name": "STB1|udp://@239.226.255.10:30120",
          "icon": "airplay",
          "displayname": "CONF 2258"
        },
        {
          "name": "STB1|udp://@239.226.255.11:30120",
          "icon": "airplay",
          "displayname": "CONF 2260"
        },
        {
          "name": "STB1|https://streaming.byu.edu:8443/marriottcenter/stream01/playlist.m3u8",
          "icon": "airplay",
          "displayname": "Marriott Center"
        }
      ]
    },
```
```
  "inputConfiguration": [
    {
      "icon": "settings_input_hdmi",
      "name": "HDMI1"
    },
    {
      "icon": "input",
      "name": "HDMI2"
    },
    {
      "name": "OF1",
      "icon": "airplay",
      "subInputs": [
        {
          "name": "MS1",
          "icon": "airplay",
          "displayname": "A106"
        },
        {
          "name": "MS2",
          "icon": "airplay",
          "displayname": "A110"
        },
        {
          "name": "MS3",
          "icon": "airplay",
          "displayname": "A112"
        },
        {
          "name": "MS4",
          "icon": "airplay",
          "displayname": "A116"
        },
        {
          "name": "MS5",
          "icon": "airplay",
          "displayname": "A118"
        },
        {
          "name": "MS6",
          "icon": "airplay",
          "displayname": "A120"
        }
      ]
    }
  ],
```
6. Camera Controls
> * Camera controls is only available in Cherry
> * Camera control information is located in the ui-configuration which contains links to the aver service
> * location of the configuration ui-configuration>ROOM-ID>presets
```
    {
      "name": "ITB 1106",
      "displays": [
        "D1"
      ],
      "icon": "videocam",
      "cameras": [
        {
          "displayName": "Camera",
          "panRight": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/pantilt/right",
          "panLeft": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/pantilt/left",
          "panTiltStop": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/pantilt/stop",
          "reboot": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/reboot",
          "stream": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/stream",
          "tiltDown": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/pantilt/down",
          "tiltUp": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/pantilt/up",
          "zoomIn": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/zoom/in",
          "zoomOut": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/zoom/out",
          "zoomStop": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/zoom/stop",
          "presets": [
            {
              "displayName": "Room",
              "savePreset": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/savePreset/0",
              "setPreset": "https://aver.av.byu.edu/v1/Pro520/ITB-1106-CAM1.byu.edu:52381/preset/0"
            }
          ]
        }
      ],
      "audioDevices": [
        "D1"
      ],
      "inputs": [
        "PC1",
        "ATV1",
        "HDMI1"
      ],
      "independentAudioDevices": null,
      "recording": {
        "start": "http://localhost:8016/10.5.34.167/ITB1101JACK1/volume/mute",
        "stop": "http://localhost:8016/10.5.34.167/ITB1101JACK1/volume/unmute",
        "maxTime": 120
      }
    }
```
7. Audio Groupings
> * A configuration that allows for grouping audio devices by use.  This is flexiable and implemented in the ui-configuration
> * This was implemented for rooms that have church that have different microphone requirements.
> * Configuration is found in ui-configuration>presets>audioGroups
```
 "presets": [
    {
      "name": "Podium",
      "icon": "videocam",
      "displays": [
        "D1",
        "D2"
      ],
      "audioDevices": [
        "D1",
        "D2"
      ],
      "inputs": [
        "PC1",
        "PC2",
        "HDMI1",
        "HDMI2"
      ],
      "independentAudioDevices": [
        "MIC1",
        "MIC2",
        "MIC3"
      ],
      "audioGroups": {
        "Church": [
          "MIC12",
          "MIC18",
          "MIC14"
        ]
      },
```
8. Hidden Displays
> * A configuration that hides a display from showing on the UI
> * This was implemented in the MB where the Clevertouch display is the video switcher with an HDMI output to the projector and the projector needing to be powered on/off with the system.
> * Configuration is done via adding a hidden role in devices>D1>roles
```
  "roles": [
    {
      "_id": "VideoOut",
      "description": "Acts as a video output device"
    },
    {
      "_id": "AudioOut",
      "description": "Acts as a video output device"
    },
    {
      "_id": "hidden",
      "description": "ooga booga"
    }
  ],
```