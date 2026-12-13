# MathDuino — web demo

This is the browser part of MathDuino, a bottle-recycling points kiosk that
runs on an ESP32 board.

The published copy runs on **sample data**. There is no board behind this
address, so card taps, buttons, claims and shop edits are simulated in the
browser.

- Home: score, goal and the difficulty choice (Easy, Average, Difficult).
- Shop: items you can claim with stars.
- Admin: PIN `2468`, then users, shop items and the activity log.

To try a card tap, open the page and click the big heading.

The real kiosk page is served by the board at `http://192.168.4.1` and uses the
same layout with live data from the reader, the bottle sensor and the buttons.

Source of this page: `MathDuino/data/index.html`. Build the demo with
`bun MathDuino/tools/build-site.js`.
