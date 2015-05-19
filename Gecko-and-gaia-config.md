# Gecko / B2G

A custom nightly gecko needs to be built with patches.

Clone B2G:
<pre>git clone https://github.com/mozilla-b2g/B2G.git</pre>

Then apply patches to B2G/gecko (some are already applied):

- https://bugzilla.mozilla.org/show_bug.cgi?id=1161288 : allows a serviceworkers to run in an fxOS app
- https://bugzilla.mozilla.org/show_bug.cgi?id=1161684 : allows a fetchevent to be triggered for app:// requests
- https://bugzilla.mozilla.org/show_bug.cgi?id=1132436 : avoid a bug when using promise in serviceworkers
- this pref patch:
```diff
From: Augustin Trancart <augustin.trancart@gmail.com>

diff --git a/browser/app/profile/firefox.js b/browser/app/profile/firefox.js
--- a/browser/app/profile/firefox.js
+++ b/browser/app/profile/firefox.js
@@ -1889,9 +1889,15 @@ pref("readinglist.scheduler.enabled", tr
 pref("readinglist.server", "https://readinglist.services.mozilla.com/v1");
 
 // Don't limit how many nodes we care about on desktop:
 pref("reader.parse-node-limit", 0);
 
 // Enable Service workers for desktop on non-release builds
 #ifdef NIGHTLY_BUILD
 pref("dom.serviceWorkers.enabled", true);
+pref("dom.caches.enabled", true);
+pref("security.csp.enable", false);
+pref("dom.serviceWorkers.testing.enabled", true);
+pref("network.disable.ipc.security", true);
 #endif
```

Then build and flash B2G (see [readme](https://github.com/mozilla-b2g/B2G))

# Installing the application

- clone sw_fm repository
- open WebIDE and connect to your device
- Project -> Open Pakcaged App -> sw_fm/manifest.webapp
- Use the *wrench* icon to debug the app (and see the logs)