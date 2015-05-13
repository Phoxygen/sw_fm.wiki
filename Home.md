This repository contains the experiment of fitting an app to the new architecture of gaia.

This page contains all the general information about this project. You can also get started by [[building your gecko and installing the app|Gecko-and-gaia-config]], see a general description of [[the file structure|File-Hierarchy-of-the-app]] to show yourself around or read an introduction to [[the bridge|The-Bridge]].

## Preliminary reading

[The new Gaia architecture proposal](https://wiki.mozilla.org/Gaia/Architecture_Proposal)

[Promise, a new technology of ECMAScript6](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Promise.jsm/Promise)

[BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API)

[Service Worker page on MDN](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorker)

## General principle of the new architecture

As a quick and very incomplete summary (see the gaia architecture for a better overview), we want to separate apps into 2 parts: frontend code and backend code. 

**Frontend** code is on the main thread and responsible for all the display stuff. It has access to the DOM and the regular apis an app/website has. Frontend code might be separated into views that would be in iframe (see [This part of the new architecture](https://wiki.mozilla.org/Gaia/Architecture_Proposal#Front-End) ). It executes into the window thread

**Backend** code would be executed on Workers ({Shared,Service}Workers). They won't have any access to the dom, but won't block the ui thread either (again, see the corresponding part on the gaia architecture proposal). They will be started/stopped by the system according to some heuristics (app goes to background, system is low on memory...) to claim resources such as memory, cpu time, power consuption.

**The bridge** component is an helper to facilitate the communication between these 'capsules', ie between the iframes, Workers, ui thread. It is fully async, exposes Promises on both side and uses postMessages under the hood.

**The different level of caching** that are described in this architecture page leverage ServiceWorkers to act as a proxy and serve cached results (computed result, offline resources, pre-rendered HTML...) when it is relevant.

## Goal of this repository - experimentation

The goal of this repository is _not_ to perfectly retrofit the fm application to match the new architecture. Instead, it is a playground for experimentation to validate 2 key points of this architecture: 

- the memory gain when killing some backend code, and the effect on UX when restarting it.
- the effect of RenderCache on perceived performance.

### Memory gain when killing a server

The server we're going to experiment this on is the 'logic' server. It is easy to work on it because it is an iframe, so killing it is just a matter of removing it from the DOM.

As the time of this writing, killing and recreating the iframe is done on the onvisibilitychange of the app (so when it goes to background/foreground). The iframe is correctly killed when going to background and correctly recreated when going back to foreground, but after this, a great part of the logicAPI does not work any more

The gain on memory can be measured by running:
```bash
watch adb shell b2g-procrank
```

### RenderCache

The RenderCache can be used by calling `logicAPI.savePage()` on the web console. It will save the current dom. Next time this url is accessed, the page will be fetched from the cache instead of from the network/re-contructed by some js code.

Actual problem: FetchEvent do not fire for app:// url, which makes this not working on a real app. I've linked to the bug on the config page, but haven't tested the attached patch.
