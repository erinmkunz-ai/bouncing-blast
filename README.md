# Bouncing Blast

A one-finger ricochet game for little kids. Drag to aim, let go to fire, and bounce the ball off walls to pop the smiley friends. Levels keep going forever and slowly get harder: walls, hiding friends, moving friends, helmets, and cages opened by buttons and levers.

Works offline and installs as a home-screen app on iPhone and iPad: open the site in Safari → Share → **Add to Home Screen**.

## Anonymous gameplay stats

The game sends a few anonymous events (Play, Level reached, Start over, Sound off, Session, Error) to our Cloudflare relay, which strips the IP address and forwards them to Plausible (site `bouncingblast.2brothersgames.com`). No IDs, names or location are sent, and nothing is sent while offline. Inside the iOS app the events go through the app's `stats` message handler. New event names or properties must also be added in Plausible, and every stat must stay within https://2brothersgames.com/privacy.html
