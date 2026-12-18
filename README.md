# AR Strike

A multiplayer augmented-reality shooter that runs in the phone browser. Each player holds their phone as the weapon: the rear camera is the view, a rifle is drawn over it, and a shot counts when the crosshair is on an opponent's body.

No backend and no build step — a single `index.html`.

## Features

- 2–8 players per room, joined with a 4-character code
- Free-for-all or Red vs Blue teams (no friendly fire)
- Host sets the kill target (5–30) and the match length (3, 5, 10, 15 minutes or no limit)
- 3-second countdown, synced match clock, one-minute warning
- When time runs out the side with the most kills wins; ties go to points, then fewest deaths, otherwise a draw
- Live scoreboard (☰ button) and final results with kills, deaths, headshots, points and MVP
- Five weapons, each with its own ammo, switched from the bar above the buttons
- Health regeneration: health comes back 5 seconds after the last hit taken
- Kill streaks: every 3 kills without dying gives full health and full ammo
- Headshot callouts, hit markers, kill feed showing the weapon used
- Respawn with a 2-second spawn shield, live opponent health chips, final standings
- Team radio: hold **TALK** to speak to your teammates only (to everyone in free-for-all)
- Solo practice mode

| Weapon | Head / Torso / Limb | Mag | Notes |
|---|---|---|---|
| Rifle | 90 / 35 / 20 | 30 | Automatic, all-round |
| SMG | 50 / 18 / 11 | 40 | Fastest fire rate |
| Pistol | 70 / 30 / 16 | 12 | One shot per tap, quick reload |
| Shotgun | 100 / 80 / 45 | 6 | Wide aim, damage drops with distance |
| Sniper | 150 / 85 / 45 | 5 | SCOPE button zooms, tight aim |

## How it works

- **Aim detection** — TensorFlow.js MoveNet finds the person in the camera feed. On each shot the crosshair is tested against their head, torso and limbs.
- **Who was hit** — in the room, tap **Scan** next to a player and aim at their chest. The game stores the colour of their top and shares it with everyone. On a hit, the colour under the crosshair picks the matching player. In a match you can also tap an opponent's name chip to lock onto them manually; the lock overrides the colour match.
- **Networking** — PeerJS (WebRTC data channels). The room creator's phone is the hub: it relays events and keeps the score.

## Deploy on GitHub Pages

1. Create a repository and upload `index.html` and `README.md`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.
3. Open `https://<username>.github.io/<repo>/` on every phone.

The camera only works over HTTPS, which GitHub Pages provides.

## Play

1. Everyone opens the site and allows camera access.
2. One player taps **Create room** and shares the code. The others enter it and tap **Join**.
3. Scan each player (one scan per player is enough — it is shared).
4. The host picks the mode and target, then taps **Start match**.
5. Hold **FIRE** to shoot, **RELOAD** to reload, tap a weapon name to switch. The crosshair turns red when it is on a body.

## Tuning

Weapon stats are in the `WEAPONS` table and everything else (healing, streak reward, respawn, kill targets, maximum players) is in `CFG`, both at the top of the script.

## Known limits

- Colour matching needs players to wear visibly different tops. With similar tops, use the name-chip lock.
- With exactly one living opponent, no scan or lock is needed.
- Hits are reported by the shooter's phone, so it is built for friendly play, not anti-cheat.
- Detection needs reasonable light and works best within about 1–6 metres.
- If the host leaves, the room closes.
- Phones connect peer-to-peer; some mobile networks block this. If joining fails, put all phones on the same Wi-Fi.
