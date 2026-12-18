# Cam Duel

A two-player online shooter where both players' webcams are inside the game.
It's a single static page (`index.html`): there's no server code. Players connect
browser to browser over WebRTC, using PeerJS's free public server to find each other.

## Put it on Render (free)

1. Push this folder to a new GitHub repository.
2. On https://dashboard.render.com click **New → Blueprint** and pick that repository.
   Render reads `render.yaml` and creates a free **static site** called `cam-duel`.
   (You can also use **New → Static Site** and set *Publish directory* to `.` with an empty build command.)
3. When it's live you get a link like `https://cam-duel.onrender.com`.

## Play

1. Open the link, click **Turn on my camera**, type your name and click **Create a room**.
2. Click **Copy invite link** and send it to your friend.
3. Your friend opens it, turns on their camera and clicks **Join**.

The camera only works on `https://` links (Render gives you one) or on `localhost`.
In-game voice is off by default because you're probably already on a call. Press **Mic** to turn it on.

## Controls

- Move: `W A S D`
- Aim: mouse
- Shoot: click (hold to keep firing)
- Grenade: `E` or right-click
- Dash: `Space`
- Reload: `R`
- Switch gun: `1 2 3` or `Q`

On phones and tablets there's a joystick and Fire, Nade, Dash and Gun buttons. Your aim locks onto your friend automatically.
