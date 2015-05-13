
Here is a quick summary of the file organisation of the app.

## app/configuration.json 

Contains the different servers configuration. It is parsed by the startup script (app/views/main/js/startup.js) to create the different servers.

Its content at the time of writing is:
```json
{
  "../../servers/main/server.js": {
    "contracts": ["history", "favorites"],
    "type": "Worker"
  },  

  "../../apis/index.html": {
    "contracts": ["events"],
    "type": "Window"
  },

  "rendercache": {
    "contracts": ["rendercache"],
    "type": "ServiceWorker"
  },

  "../../servers/main/logic/index.html": {
    "contracts": ["logic"],
    "type": "Window"
  }
}
```

It will therefore creates 2 ServiceWorkers (Worker is aliased to ServiceWorker in the current state of the project) and 2 iframes.

## app/apis 

contains the 'events' server, responsible for listening to various events (as antennaavailable, onvisibilitychange etc)

## app/servers

contains other servers: the worker containing the history and favorite servers, and the iframe containing the logic server (that creates the logicAPI).

## app/shared

Shared code for both serviceworkers and window/iframe. If 

## app/views

contains the 3 views of the application (the main UI and the 2 overlays that displays when you are in plane mode or when there is no antenna).
app/bridge



