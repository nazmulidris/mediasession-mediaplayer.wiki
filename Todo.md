# Open issues:
- *Notification swipe on pause does nothing* - When playback is paused, and the notification is swiped away, it doesn't fire the stop action. 
- *Clean notifications* - Clean up the notifications code so that it doesn't do anything needless.
- *Audio Focus* - Create Audio focus support for MediaPlayer holder.
- *Robust client code* - Clean up the client code in MainActivity to consolidate usage of MediaBrowser API in 
  a separate place than the Activity code.
- *Good UI* - Create a good UI for the app (currently it has no UI).

# Resolved:
- *Unexpected service death* - When playback is paused, and the notification is swiped away, it doesn't fire the stop action. Subsequently, when the service is destroyed by Android (when the MainActivity is moved away from the foreground and 1 minute passes), it triggers onDestroy on the service. This in turn causes the MediaControllerCallback.onSessionDestroyed() to be called. I hook into this and clean up the Activity's state as if it was first launched (clear out the state data from the previously dead MusicService). [Look at the code for details](https://github.com/nazmulidris/mediasession-mediaplayer/commit/202b513c380aa449d433d98ff8fd24790cfe5a0a).

# Future enhancements:
- ExoPlayer integration.