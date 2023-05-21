# Starting the Server
## Prerequisites
- Reading comprehension
- [Node.js](https://nodejs.org/en/download)
- [MongoDB](https://www.mongodb.com/try/download/community)
## Before Running the Server
0. Clone the project (`git clone https://github.com/rafi1212122/BH3_PS.git`) or download as zip.
1. Run `npm install` in the project directory.
2. Put your extracted [resources](https://crepe.moe/ek9bdr3S) in the `resources` directory.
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