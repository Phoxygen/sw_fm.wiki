A custom nightly gecko needs to be built with these patches:

- https://bugzilla.mozilla.org/show_bug.cgi?id=1161288 : allows a serviceworkers to run in an fxOS app
- https://bugzilla.mozilla.org/show_bug.cgi?id=1161684 : allows a fetchevent to be triggered for app:// requests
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
- Also this patch for promises with service workers: https://www.dropbox.com/s/srscbavn7sd20mr/service-worker-patch?dl=0

