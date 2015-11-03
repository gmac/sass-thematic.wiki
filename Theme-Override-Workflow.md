In this workflow, Sass is compiled into a base CSS asset, and rendered using default values for theme variables. Then, a secondary asset is compiled with _only_ the Sass rules that implement theme variables. This secondary asset is very small by comparison to the first, and is rendered once using each set of theme variables. By placing a themed CSS asset onto a page after the base CSS asset, the themed asset will override the appearances of themed elements.

![override](http://f.cl.ly/items/1n3f1c1Z3X2Q2K121O3T/theme_override.png)

SassThematic assists this workflow by parsing Sass source trees, and then pruning out Sass rules that do not implement theme variables. This reduced Sass may then be compiled with multiple sets of theme variables, or processed into a [[template|Theme Template Workflow]].

**Pros**

 * Conventional Sass workflows; the base asset is compiled using any standard Sass build tool.
 * Theme overrides are fairly easy to generate using manual build tasks.
 * All theme variables are available during Sass compile, so may be utilized by Sass.

**Cons**

 * More CSS asset requests and file weight. Also, (slightly) slower CSS rendering performance.
 * Layered CSS rules make style selectors clunky to target (especially zero-weight selectors such as `:hover` conflicting between base and override sheets).
 * Tricky to live-compile theme override assets during active development, therefore harder to see accurate previews of the themed presentation.
 * Tricky app integration when mapping revisioned static assets to specific theme contexts.
 * Slower to deploy when compiling one additional asset for each set of theme variables.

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

## 4. Render

Lastly, pruned Sass is rendered into plain CSS with custom sets of theme variables.

```javascript
thematic.renderThemeCSS({
  file: './main.scss',
  varsFile: './_theme_vars.scss',
  themeData: '$theme-color: hotpink;',
}, function(err, cssString) {
   console.log(cssString);
});
```

**Result:**

```css
.theme { color: hotpink; }
.include-theme { color: hotpink; }
```

Alternatively, this step in the process could transform the override stylesheet into a [[template|Theme Template Workflow]].

# Pruning for overrides

SassThematic currently supports the following pruning implementations:

* Removing unthemed rulesets and declarations.
* Removing unthemed mixins and their `@include` implementation.
* Removing unthemed `@extend` implementations.
* Removing unthemed loops (`@for`, `@each`), with basic local variable inflection.

This parser is a self-acknowledged 90% system that attempts to provide good automation for conventional use cases. Sass is a complex and nuanced language, therefore all of these pruning implementations undoubtedly have holes. For best results, review the [tests specs](https://github.com/gmac/sass-thematic/tree/master/test) to see what capabilities exist, and moderate complexity while implementing theme variables.

# API quick reference

I want to...

* just generate an AST of my deeply-nested source tree with all `@import` statements resolved. Use `parseAST` (full) or `parseThemeAST` (reduced).
* just generate a string of Sass rules that implement theme variables. Use `parseThemeSass`.
* render a CSS override asset using a custom set of theme variables. Use `renderThemeCSS`.