# Handset

Handset is a phone-to-TV remote that runs in a web browser. Nothing is installed on the TV.

**Live site:** https://leahcimomentropolitan-create.github.io/handset/

It is one file, `index.html`, with no build step and no server of its own. It loads two small libraries from a CDN (mqtt.js and qrcode-generator), and Google's Cast library only when you pick Chromecast.

## Mode 1: Code link (works everywhere)

1. On the TV, open the page in the TV's web browser and tap **This device is the TV**. The TV shows a 4-character code and a QR code. The code never uses 0, O, 1 or I, so it is hard to misread.
2. On the phone, scan the QR code (it opens the page with the code already filled in, like `?code=K7PM`), or tap **Use this device as a remote** and type the code.
3. The remote has four tabs:
   - **Keys**: arrows, OK, Back, Home, Menu, rewind, play/pause, fast-forward, stop, volume and mute.
   - **Trackpad**: slide to move a pointer on the TV page, tap to click.
   - **Keyboard**: an on-screen keyboard, or your phone's own keyboard. The text appears on the TV page.
   - **More**:
     - **Play media**: paste a video or audio link (mp4, webm, mp3 and so on) or a YouTube link. It plays full screen on the TV.
     - **Send photo**: take a photo or pick one from the gallery. The phone shrinks it (longest side 1280 pixels, about 220 KB or less) and sends it in small parts. The TV checks that every part arrived and asks again if not.
     - **Leave a note**: shows a note on the TV.
     - **Clock**: shows a full-screen clock on the TV.

### How the two devices talk

There is no server of our own. Both pages connect to free public MQTT message relays over secure WebSockets (wss), which works from an https page with no account or key:

- HiveMQ: `wss://broker.hivemq.com:8884/mqtt`
- EMQX: `wss://broker.emqx.io:8084/mqtt`
- Eclipse Mosquitto test broker: `wss://test.mosquitto.org:8081/mqtt`

Each page connects to all three at the same time and sends every message on each one that is up. The other side ignores copies it has already seen. So the link keeps working if one or two relays are down. The TV listens on `handset/v1/CODE/to-tv` and the phone on `handset/v1/CODE/to-phone`.

Please note: these are shared public relays. Anyone who guesses a 4-character code could send messages to that TV page while it is open. Do not use it for anything private. Leaving TV mode ends the session.

## Mode 2: Direct connect (real smart TVs)

Type the TV's IP address, or scan: type the first three numbers of your home network (for example `192.168.1`) and tap **Scan for TVs**. The browser cannot read its own IP address, so it cannot find the subnet by itself. Once connected, the same remote sends that brand's key commands.

### What really works, brand by brand

A page served over https (like the GitHub Pages site) is not allowed to send plain http or ws requests. Browsers call this "mixed content" and block it. TVs that offer a secure port use a certificate the browser does not trust. Browsers may also stop public websites from reaching devices on your home network (Private Network Access), and many TV services do not allow web pages from other sites to read their answers (CORS).

| Brand | How Handset talks to it | From the https site | Workaround |
|---|---|---|---|
| Roku | HTTP on port 8060 (ECP) | **Blocked** (mixed content) | Open Handset from a local http server (see below). On the Roku, "Control by mobile apps" must be enabled. Roku does not let web pages read its replies, so Handset cannot confirm a key arrived. |
| Samsung (Tizen) | WebSocket on 8001, or secure 8002 | **Maybe.** 8001 is blocked. 8002 fails unless you first open `https://TV-IP:8002` in the same browser and accept the certificate warning. Then the TV shows an Allow prompt. | Accept the certificate, or use the local http copy. |
| LG (webOS) | WebSocket on 3000, or secure 3001 | **Maybe.** Same as Samsung: visit `https://TV-IP:3001` first and accept the warning, then accept the pairing prompt on the TV. | Accept the certificate, or use the local http copy. |
| Sony Bravia | HTTP on port 80, IRCC with a pre-shared key | **Blocked** (mixed content) | Local http copy, and set a pre-shared key on the TV. Sony also needs special headers, so the browser asks the TV for permission first (CORS). If the TV does not allow it, keys will not arrive. |
| Philips | JointSpace on 1925 (http) or 1926 (https) | **Blocked or unlikely.** 1925 is blocked; 1926 has an untrusted certificate. Newer Android Philips TVs also need PIN pairing and a digest login, which this version does not do. | Local http copy, for older models. |
| Chromecast / Google TV | Google Cast Web Sender SDK | **Should work in Chrome** on Android or desktop, on the same Wi-Fi. Cast a video link from More > Play media. Photos from the phone cannot be cast directly because Cast needs a web address. | Use Chrome. Cast is not available in Safari or Firefox. |

**Local http copy:** download `index.html`, then on a laptop on the same Wi-Fi run `python -m http.server 8000` in that folder, and open `http://LAPTOP-IP:8000/` on your phone. From a plain http page the browser allows plain http and ws connections to the TV. Opening the file directly (`file://`) also avoids mixed content, but some browsers limit pages opened this way.

No real TV was available during testing. Direct connect was tested against a stand-in server and unreachable addresses, to check that scans run and errors are explained clearly.

## Devices on my Wi-Fi

This panel knocks on every address from `.1` to `.254` of the subnet you type, on common ports (80, 443, 8001, 8002, 8008, 8009, 8060, 1925, 1926, 3000, 3001), 20 addresses at a time, and lists the ones that answer. It guesses the brand from the port that answered.

Limits: browsers cannot truly list a network. They cannot see device names or MAC addresses. The page can only tell "something answered" from "nothing there" by whether a knock succeeds, fails quickly or times out. From the https site, plain http and ws knocks are blocked, so only secure ports are really tested. The **Guess this device's own IP** button uses WebRTC, but modern browsers usually hide the address behind a private `.local` name.

## Files

- `index.html`: the whole app
- `.nojekyll`: tells GitHub Pages to serve the files as they are
- `README.md`: this file
