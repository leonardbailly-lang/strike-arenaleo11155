# Strike Arena Online

The game plus a tiny room server, so anyone with the link can play together. No Claude account needed.

## Put it online (free)
1. Create a new GitHub repository and upload everything in this folder (keep `public/`, `server.js`, `package.json`, `render.yaml`).
2. On render.com: New > Web Service > connect that repo. It reads `render.yaml`, so just press Deploy.
3. Open the `https://....onrender.com` link. In the game: Online > Create room > send the 4-letter code (or the link) to friends.

Free Render services sleep after ~15 min idle; the first visit afterwards takes about 30 s to wake. Rooms live in memory, so a restart empties them.

## Run locally
    npm install
    npm start        # http://localhost:3000

Everything the game sends goes through `public/shim.js` (WebSocket to `/ws`).

## Online rooms
The room host (whoever created the room) picks:
- Mode: Bomb defusal (default, normal rounds, buy menu, plant and defuse) or Team deathmatch.
- Bots: fill each team with bots up to 5v5, or players only.
- Teams: friends on opposite teams, or friends together (Counter-Terrorists or Terrorists).
The first player in a match runs the bots; if they leave, the next player takes over.

## Friends
Open 👥 Friends in the menu. Share your 6-character code; friends add you by entering it (both must be online at that moment). You see who is online or in a room, can Join them, or Invite them to your room. The friends list is saved in your browser.

## Levels
Kills, wins and round rewards give XP. Open 🎁 Level in the menu to claim a reward for each level up to 30 (free cases, gems). Level 30 gives the Santa Claus agent.

## Submarine map
Map 9 is a submarine with big windows; sharks swim past outside.

## Last Seat

A table in a dark room, one revolver on a spinner, one bullet in six chambers. On each turn the gun goes off at that player first; if it clicks, they choose who it fires at. The last one sitting wins.

- Solo: pick **Last Seat** on the menu (4 to 10 chairs, every player for themselves or CT vs T).
- Online: pick **Play Online**, then set Mode to **Last Seat** or **Last Seat: teams**. Bots can be on (10 chairs) or off (players only, 2 or more).
- Your avatar is the agent equipped in your inventory.

## Blood effects

Hits and deaths show blood in every mode. Players can turn it off in Settings > Blood effects.

## Graphics

Settings > High quality graphics switches detailed textures, surface relief and ground clutter on or off (on by default). Turn it off on slow computers.
