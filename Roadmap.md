Anything on this page is speculative and may change anytime. Discuss on the [Community page](https://plus.google.com/u/0/communities/103447253937737054097).

### X Upgrade via In-App Billing
**[Merged, in Beta]** Development has started in the **one-app** branch.

Deprecate the X version, make features available through In-App billing.
Convert X version to a key which unlocks the In-App purchase.
Using the beta version unlocks the upgrade as well.

### Gradle build
Change folder hierarchies, create gradle build files. Make sure we have proper dependency management, currently it is unclear which versions of an Android library a certain commit does use.

### Updates using SyncAdapter
**[Merged, in Beta]** Experiments in **syncadapter** branch.

Use a SyncAdapter to download show information. Supports automatic periodic background updates, manual syncing. Issues: trakt activity should be queried more often, maybe separate that or trigger manual syncs on app launch (at most every 15mins or so as we do right now).

### Google AppEngine Backend
Experiments in **endpoints** branch.

1. Sync shows (most important SG specific favorite state, last watched episode, etc.)
2. Sync episodes (watched/collected state)
3. Sync lists

Make use of [Google Cloud Endpoints](http://www.youtube.com/watch?v=v5u_Owtbfew).

### Nav drawer rework
Experiments styling existing drawer in **navdrawer** branch.

A drawer which overlays the content and adheres to (some) [Android Design Guidelines](developer.android.com/design/patterns/navigation-drawer.html) makes much more sense than the current android-menudrawer we use. Also many apps will probably switch to this design.

### Image caching
Experiments in **picasso** and **volley** branches.

The current ImageDownloader used does not properly do disk caching (e.g. it will not clean up old files, this has to be done manually). Look into using [Picasso](square.github.io/picasso/), [Volley](https://android.googlesource.com/platform/frameworks/volley) or a similar external library. Picasso looks like the best bet, however it does not support setting alpha on drawables right now.

### Backup Tool improvements
* **[In Beta]** Better progress reporting
* Choose backup folder
* Choose restore file