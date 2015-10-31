In this approach, full Sass is compiled into a complete CSS asset with theme variables transformed into application-specific template fields. This CSS template asset is served as a view by a web application, and theme variable values are rendered into the asset at runtime.

```css
/* ERB */
.themed { color: <%= @theme[:theme_color] %>; }

/* Handlebars */
.themed { color: {{ theme_color }}; }
```

SassThematic aids this approach by transforming theme variables into Sass compiler-safe field identifiers, and then post-processes for transforming identifiers back into values (for a CSS asset), and into interpolation fields (for a template asset).

**Pros**

 * Fewer network requests, less file weight, and faster browser rendering than theme overrides.
 * Drastically simpler (and more predictable) styling than with theme overrides.
 * Really easy app integration – just serve CSS as a view rendered with a set of theme variables.
 * Faster deploy – compile _one_ CSS asset that gets rendered at runtime, versus compiling `N` unique assets during deploy for each set of theme variables.

**Cons**

 * Involved setup process, and requires a highly-customized Sass workflow to generate.
 * Tricky to live-compile template assets during active development.