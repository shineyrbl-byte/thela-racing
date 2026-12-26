# Thela Racing

Five fruit carts, one long hill and no brakes worth the name. Bring the mangoes down.

**Play it: https://shineyrbl-byte.github.io/thela-racing/**

![Thela Racing](screenshot.png)

## How to play

Steer with the left and right arrows and brake with the down arrow. On a phone, press the left or right side of the screen. Fast corners throw you outwards. Holes, cows and fences cost mangoes, and the first cart at the market gets the best price. Three roads.

## How it works

The road is a list of short pieces, each with a bend and a slope, drawn from far to near on a plain canvas. No 3D library. The tests drive every road with three drivers: one who steers, one who lets go, and one who only brakes. The one who steers must earn the most.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
