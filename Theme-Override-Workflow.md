In this workflow, full Sass is compiled into a complete base CSS asset, and rendered with default values for theme variables. Then a secondary asset is compiled with _only_ the Sass rules that implement theme variables. This secondary asset is very small by comparison to the first, and is rendered once with each set of theme variables. By placing a themed CSS asset onto a page after the base CSS asset, the themed asset will override the appearances of themed elements.

![override](http://f.cl.ly/items/3v1L2m2W013X0A2G2C2c/override.png)

SassThematic aids this approach by parsing a complete Sass source tree, and then pruning out Sass rules that do not implement theme variables. This reduced Sass source may be compiled with multiple sets of theme variables, or be compiled into a CSS template for runtime rendering.

**Pros**

 * Conventional Sass workflow. The base asset is compiled using any standard Sass build tool.
 * Theme overrides are fairly easy to generate using manual build tasks.

**Cons**

 * More CSS asset requests and asset weight due to loading multiple CSS files. Also, (slightly) slower CSS rendering performance.
 * Layered CSS rules make style selectors clunky to target (especially zero-weight selectors such as `:hover` conflicting between base and override sheets).
 * Tricky to live-compile theme override assets during active development, therefore harder to see accurate previews of the themed presentation.
 * Slower to deploy when `N` override assets must be pre-compiled; one for each set of theme variables.

# Process

## 1. Structure

First, we setup a sanctioned file in our Sass library that defines all theme variables. We'll extract the names of these theme variables when generating a theme stylesheet. For example:

**In *_theme_vars.scss*:**

```css
$theme-color: green;
```

**In *_other_vars.scss*:**

```css
$other-color: red;
```

**In *main.scss*:**

```css
@import 'theme_vars';
@import 'other_vars';

@mixin mixin-other {
  color: $other-color;
  font-family: serif;
}

@mixin mixin-theme {
  color: $theme-color;
  font-family: serif;
}

.other {
  color: $other-color;
  font-family: serif;
}

.theme {
  color: $theme-color;
  font-family: serif;
}

.include-other {
  @include mixin-other;
}

.include-theme {
  @include mixin-theme;
}
```

Now we can run SassThematic with references to our theme variables file, and to our main Sass file. All SassThematic methods operate similar to [node-sass](https://www.npmjs.com/package/node-sass), with an `includePaths` option for resolving imports:

```javascript
var thematic = require('sass-thematic');

thematic.parseThemeSass({
  varsFile: './styles/_vars.scss',
  file: './styles/main.scss',
  includePaths: ['./lib/']
},
function(err, sassString) {
  console.log(sassString);
});
```

## 2. Parse

Next, SassThematic reconstitutes our main Sass file's deeply-nested source tree of `@import` statements, and then parses that flattened source into a complete abstract syntax tree (AST) using the fabulous [gonzales-pe](https://github.com/tonyganch/gonzales-pe) lexer:

```css
$theme-color: green;
$other-color: red;

@mixin mixin-other {
  color: $other-color;
  font-family: serif;
}

@mixin mixin-theme {
  color: $theme-color;
  font-family: serif;
}

.other {
  color: $other-color;
  font-family: serif;
}

.theme {
  color: $theme-color;
  font-family: serif;
}

.include-other {
  @include mixin-other;
}

.include-theme {
  @include mixin-theme;
}
```

You may use SassThematic's `parseAST` method to reconstitute your deeply-nested source tree into a flattened source tree with all `@import` statements resolved.

## 3. Prune

Now SassThematic traverses the parsed AST, dropping any rulesets and/or declarations that do not implement a theme variable (dropped syntax is replaced by a comment). This pruning accounts for `@include`, `@extend`, and many other inflected rule dependencies. This results in a minimal Sass file that can be compiled with new theme variables prepended:

```css
// varsfile
$other-color: red;

// mixin

@mixin mixin-theme {
  color: $theme-color;
  // declaration
}

// ruleset

.theme {
  color: $theme-color;
  // declaration
}

// ruleset

.include-theme {
  @include mixin-theme;
}
```

Use SassThematic's `parseThemeSass` method to generate this reduced Sass source, or use the `renderThemeCSS` method to generate flat CSS using a custom set of theme variables.

## 4. Template

Parsing theme variables into a view template is generally simpler to integrate than compiling custom assets for each theme. Therefore, we can also render our Sass theme into flat CSS with variable names passed through as template fields:

```css
.theme { color: <%= theme-color %>; }
.include-theme { color: <%= theme-color %>; }
```

The only caveat with generating templates is that variable names need to pass through the actual Sass compiler as _literals_, therefore we cannot use theme variables as function arguments (ie: `tint($this-will-explode, 10)`) or in math expressions (ie: `$sad-trombone * 0.5`).

Use SassThematic's `renderThemeTemplate` method to generate a CSS file with interpolation fields in place of theme variables. This template can then be served by your app as a view, and rendered with site theme data at runtime.