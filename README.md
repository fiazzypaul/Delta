# deltahash-node

Node.js reimplementation of the original Python DeltaHash bot. Each account runs in an isolated worker with its own axios instance (session headers & proxy settings).

Files
- [`index.js`](deltahash-node/index.js:1) - main implementation
- [`package.json`](deltahash-node/package.json:1) - dependencies & start script

Usage
1. Copy your cookies into `deltahash-node/cookies.txt` (one cookie per line). If not found, the script will fall back to the python project's `Deltahash-BOT-main/cookies.txt`.
2. (Optional) Put proxies in `deltahash-node/proxy.txt` one per line (schemas supported: `http://`, `https://`, `socks4://`, `socks5://`).
3. Install dependencies: `npm install`
4. Run: `npm start`

Environment variables
- `DELTA_REF_CODE` - override referral code
- `COOKIES_FILE` - path to cookies file
- `PROXY_FILE` - path to proxies file

