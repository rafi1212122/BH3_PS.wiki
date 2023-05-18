# Starting the Server
## Prerequisites
- [Node.js](https://nodejs.org/en/download)
- [MongoDB](https://www.mongodb.com/try/download/community)
## Before Running the Server
1. Run `npm install` in the project directory.
2. Put your extracted [resources](https://anonfiles.com/74qfZ2r6zf/resources_7z) in the `resources` directory.
```
├───resources
│   └───ExcelOutputAsset
│   └───proto
```
## Running the Server
1. Run `npm start`.
    - Running this will generate `config.json`.
    - After modifying `config.json` you need to completely restart the server.
## Connecting to the Server
1. Run `mitmdump -k -s .\proxy.py` in the project directory.
2. Configure your device proxy settings to connect trough mitmproxy.
3. Run the game.
4. Log in with any username and account will be automatically created.