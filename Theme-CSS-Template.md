## Here's the deal...

**Pros**

 * Fewer network requests, less file weight, and faster browser rendering than theme overrides.
 * Drastically simpler to apply styles without an override stylesheet in the way.
 * Easy app data integration – just render your CSS as a view with site theme variables inserted.
 * Faster deploy: compile once and render at runtime, versus compiling N unique assets during deploy for each set of theme variables.

**Cons**

 * More involved setup, and requires special tooling configurations.
 * Tricky to live-compile Sass to templates during active development.