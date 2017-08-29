# Open issues:

**Queue first approach**

- Replace MediaBrowserService and MediaBrowser with own service and AIDL / IPC layer.
- Client starts with browsing content, or creating queues of content.

**SeekBar**

- Move seekbar handling into the client library and outside of the activity (pass a Seekbar into the client and it should automatically know how to handle user seeking, and updating seekbar progress with playback).

**Audio Focus**

- Create Audio focus support for MediaPlayer adapter.
- Create Audio focus support for ExoPlayer adapter.

**ExoPlayer support**
- [More info on the ExoPlayer MediaSession connector](https://medium.com/google-exoplayer/the-mediasession-extension-for-exoplayer-82b9619deb2d). Leverage this design in building out the MediaPlayer support.

**Good UI**

- Create a good UI for the app (currently it has no UI).

# Resolved:

**Sync w/ MediaSession in Activity death**

- When the Activity is destroyed, the MediaSession still runs along with the MusicService, however, the UI goes out of sync when the Activity is recreated. Leverage MediaSession to restore UI state (playing/paused, metadata loaded, and seekbar sync). Here are the [relevant docs on developers.android.com](https://developer.android.com/guide/topics/media-apps/audio-app/building-a-mediabrowser-client.html). [More info on the commit that implements this change](https://github.com/nazmulidris/mediasession-mediaplayer/commit/597679b3c42194dc3d1ca448373a3f37e5f88ac6#commitcomment-23882384).

**Seekbar integration**

- React to metadata change and playbackstate change in order to update seekbar. 
- Allow user to move seekbar to update playback progress via TransportControl.
- [Look at commit and comments to see this integration](https://github.com/nazmulidris/mediasession-mediaplayer/commit/363ef8f4c68cacb6dfac9feba639a9729f9fd21e#commitcomment-23759845).

**Robust client code** 

- By managing our own state machine (on the client) we are able to filter out MediaSession events, eg: when the app goes from Play -> Pause, then to Play, the MediaSession fires a onMediaMetadataChanged() with the same metadata (which is already loaded). In this scenario, it's possible to ignore this. [More details on the commit and comments](https://github.com/nazmulidris/mediasession-mediaplayer/commit/6389b1336e9d0e6bac90515363d8218003f91514#commitcomment-23759181).
- Extract client code out of MainActivity to consolidate usage of MediaBrowser and MediaSession in separate classes/interfaces (in client package).
- Resource cleanup is much more streamlined right now.

**Unexpected service death**

- When playback is paused, and the notification is swiped away, it doesn't fire the stop action. Subsequently, when the service is destroyed by Android (when the MainActivity is moved away from the foreground and 1 minute passes), it triggers onDestroy on the service. This in turn causes the MediaControllerCallback.onSessionDestroyed() to be called. I hook into this and clean up the Activity's state as if it was first launched (clear out the state data from the previously dead MusicService). [Look at the code for details](https://github.com/nazmulidris/mediasession-mediaplayer/commit/202b513c380aa449d433d98ff8fd24790cfe5a0a).

**Notification swipe on pause does nothing**

- When playback is paused, and the notification is swiped away, it doesn't fire the stop action. [Look at the commit comment for details](https://github.com/nazmulidris/mediasession-mediaplayer/commit/48dfe216f62a44f09554fe713aae53f7b80ab36b#commitcomment-23725144). Note that this is just a hack (not the real fix, which is below).

**Notification swipe on pause does not fire MediaButton ACTION_STOP**

- The bug was in the MusicPlayerHolder which was not correctly generating the playback state for the MediaSession. It didn't tell the MediaSession to handle the ACTION_STOP, which is why the MediaController's TransportControl's STOP would not be propagated to the MediaPlayerHolder via the MediaSession. This has been fixed [here](https://github.com/nazmulidris/mediasession-mediaplayer/commit/afb70d05ff03e6b3fa1fb0d2f8a3a3645a6fc35c#commitcomment-23735990).

**Clean notifications**

- Clean up the notifications code so that it doesn't do anything needless.

**Organize packages**

- Separate the code into packages for ui, client, service, player, etc.

# Future enhancements:

- Video playback support.