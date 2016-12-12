The Spotify plugin will expose a url containing a wav audio stream for all tracks you wish to play from the plugin. This audio stream is only available on your local network. In many cases and situations this works fine. In some cases though additional steps need to be taken in order to get the audio to play. 

There are two factors at play that determine if playback will work in a given situation.  
 1. If the device is on your local network or not.  
 1. If the device supports wav audio or not.  

In these situations playback should work fine.
* If the device is on your local network 
* If the device does not support wav audio and needs to be transcoded.

In these situations you will need to choose one of the below options to make the stream accessible externally.
* If the device is external to your network and supports wav audio

There are two ways to make the audio accessible.

## Setup Port Forwarding

Remember setting up port forwarding to allow Plex to be available externally? The procedure is the same. Use the **Streaming Port** from Spotify Channel [[preferences.|Preferences]]

## Force Transcoding

Turn on **Transcode All** in the Spotify Channel [[preferences.|Preferences]]
