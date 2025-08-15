In the current setup, we have many differing use cases that the UI needs to account for.  These use cases are documented here so that we can capture them and share them as additional use cases arise.  

1. Standard Rooms (1 display, multiple HDMI inputs)
> * This is the basic standard that is the majority of uses cases
2. Multiple Display Rooms (2-9+ displays, multiple HDMI inputs per display)
> * Cherry UI is the only one capable of handling multiple displays per control processor
> * Blueberry UI can be used but each display needs to have an control processor and sharing used (Not Preferred)
3. Independent Audio Output (Audio Control on Start Screen or on System Use Screen) 
> * Button appears in the bottom right corner of UI that allows for Audio to be controls independent of the system being powered on or off.
4. Recording Button
> * Designed to appear if system is configured to tell the QSC core to record audio from the room 
> * Built for use cases in the Music Building and the Bell Tower
5. Set Top Boxes
> * Designed to bring up a model to show a list of options under an input. 
> * Current use case is for set top boxes.  A set top box input can have multiple streams to pick from and the system will then send the information to the set top box to change streams. 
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
