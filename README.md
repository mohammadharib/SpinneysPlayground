<img src="icon.png" width="128" alt="Thursday Playground logo: a colourful pinwheel">

# Spinneys Playground

A 3D recreation of the indoor playground I went to every Thursday as a kid, rebuilt from a handful of old photos. Walk around it with friends in the browser, on a phone or a computer.

## Play

Open the site and send the link to friends. Anyone who opens it joins the same room.

For a private room, add `#room=` and any word to the end of the link, for example `…/#room=thursday`.

## Things to do

- Go down the big slide, the wavy slide and the tube slide
- Bounce and jump in the bouncy castle
- Crawl into the soft play and throw balls in the ball pit
- Watch YouTube together on the TV (paste a link on the remote)
- Draw and write on the shared doodle wall by the main door
- Sit on the sofas, spin the pinwheels, open the party-room door, chat

## Controls

| | Phone | Keyboard |
|---|---|---|
| Walk / turn | D-pad | WASD or arrow keys |
| Look around | Look stick, or drag the top screen | Drag with the mouse |
| Action | A | E |
| Jump / back | B | Space |
| Go somewhere | Tap the map | Click the map |

## How it works

Everything is in one file, `index.html`:

- 3D: [three.js](https://threejs.org) r147, loaded from jsDelivr
- Multiplayer: [Trystero](https://github.com/dmotz/trystero) peer-to-peer (WebRTC); public Nostr relays are only used for players to find each other
- TV: the YouTube IFrame Player API

There's no server. Some strict networks (certain mobile carriers, school or office Wi-Fi) block direct peer-to-peer connections.

## Hosting on GitHub Pages

Settings → Pages → Build and deployment → Deploy from a branch → `main`, folder `/ (root)` → Save.
