Open items:
- When playback is paused, and the notification is swiped away, it doesn't fire the stop action. Subsequently, when the service is destroyed by Android (when the MainActivity is moved away from the foreground and 1 minute passes), it triggers onDestroy on the service, and this doesn't send the playback.stop state to the MediaSession causing the activity to be disconnected from the service.
- Clean up the notifications code so that it doesn't do anything needless.
- Create Audio focus support for MediaPlayer holder.
- Clean up the client code in MainActivity to consolidate usage of MediaBrowser API in a separate
  place than the Activity code.

Future enhancements:
- ExoPlayer integration.