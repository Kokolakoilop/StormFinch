# Stormfinch

A 3D flying game that runs in the browser. You pilot a winged jet suit over three island cities, take missions from the people who live there, fight waves of machines and three giant bosses, and upgrade your suit at the Roost.

## Play

Open `index.html` in a browser such as Chrome or Edge. It needs an internet connection to load Three.js and the font.

There is nothing to build or install.

## Controls

| Action | Keys |
|---|---|
| Steer | Mouse, or A / D and the arrow keys |
| Faster / slower | W / S |
| Boost | Shift |
| Rise / sink | Space / C |
| Barrel roll | Q / E |
| Shoot | Click or F |
| Missile (once bought) | R |
| Land, talk, change suit | Enter |
| Missions | B |
| Retry a failed mission | Y |
| Time of day / pause | T / P |
| First person or chase camera | V |

On foot:

| Action | Keys |
|---|---|
| Look | Mouse (click once to capture it) or the arrow keys |
| Walk and sidestep | W / A / S / D |
| Sprint | Shift |
| Shoot / aim | Left click / right click |
| Reload | X |
| Take off | Space |

On phones, use the on-screen stick, sliders and buttons.

## Play online

Up to 8 people can share a game.

1. One person chooses **Play online**, then **Host a game**, and sends the five-character code or the invite link to friends.
2. Friends choose **Play online**, type the code and join.
3. The host can start a race for everyone or switch on dogfights.

Everyone sees the same players and destroyed buildings. Traffic, enemies and story missions are separate for each player. The game ends when the host leaves.

Players connect directly to each other with [PeerJS](https://peerjs.com), using its free public matching service, so people in a game could see each other's internet address. Only play with people you know. Some networks block these connections.

## What's in it

- Three cities, plus a lighthouse base with a workshop
- Ring races, wave battles and boss fights, with credits and seven upgrades
- Eight bird-themed suits, each with its own mask, wings and cannons
- Traffic that follows signals, cars that can be wrecked, and buildings that collapse into bricks

Progress is saved in the browser you play in.

## Built with

[Three.js](https://threejs.org) 0.160 (MIT licence), and [PeerJS](https://peerjs.com) 1.5.4 (MIT licence), both loaded from a CDN. Everything else is plain JavaScript in `index.html`.

### If a friend can't join

You don't need the same Wi-Fi. The game first tries a direct connection, then a relay, then an encrypted backup route through a public message server. If someone still can't join, have them open `check.html` on the same site: it shows which routes their network allows.
