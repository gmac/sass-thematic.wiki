In this approach, full Sass is compiled into a complete CSS asset with theme variables transformed into application-specific template fields. This CSS template asset is served as view by a web application, and theme variable values are rendered into the asset at runtime.

```css
/* ERB */
.themed { color: <%= @theme[:theme_color] %>; }

/* Handlebars */
.themed { color: {{ theme_color }}; }
```

SassThematic helps with this approach by providing transformations for converting theme variables into Sass compiler-safe field literals, and then post-process transformations for converting field literals into default values (for a CSS asset), and into interpolation fields (for a template asset).

**Pros**

 * Fewer network requests, less file weight, and faster browser rendering than theme overrides.
 * Drastically simpler and more predictable styling than with theme overrides.
 * Easy app integration: just render CSS as a view with a set of theme variables.
 * Faster deploy: compile one CSS asset and render it at runtime, versus compiling `N` unique assets during deploy for each set of theme variables.

**Cons**

 * More involved setup, and requires special Sass tooling to generate.
 * Tricky to live-compile Sass to templates during active development.