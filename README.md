# Muse Charm Coin Flip

A coin flipper for the Muse Charm, built like the Dice Roller in the Muse Charm Game Launcher.

Pick a coin, then shake to flip. The flip animates for a random 2-4 seconds and lands on Heads or Tails.

## Coins

- Penny, Nickel, Dime, Quarter, Half Dollar, Dollar Coin (US)
- Loonie ($1, loon) and Toonie ($2, polar bear) (Canada)

## How it works

- 480x480 Muse Charm stage, 48px safe box, camera zone kept clear, tap targets at least 48px
- Start Sensors tap-to-wake button, because the Charm WebView gives zero sensor readings until the first touch
- Shake-to-flip via the accelerometer, with a large Tap to Flip fallback
- 3D tumbling flip, metallic clink sounds, short haptics, heads/tails tally
- Quit button back to the Games launcher

## Use it

Open `index.html` in a browser, or load it as a Muse Space. It is a single self-contained file.

Built following the measured Muse Charm spec in [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo).
