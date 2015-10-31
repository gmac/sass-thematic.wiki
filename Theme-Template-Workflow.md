In this workflow, Sass is compiled into a CSS asset with theme variables transformed into application-specific template fields. This CSS template asset is served as a view by a web application, and theme variable values are rendered into the asset at runtime.

```css
/* ERB */
.themed { color: <%= @theme[:theme_color] %>; }

/* Handlebars */
.themed { color: {{ theme_color }}; }
```

SassThematic aids this workflow by transforming theme variables into compiler-safe field identifiers, and then transforming those back into interpolation fields (for template assets), or plain values (for CSS assets).

**Pros**

 * Fewer network requests, less file weight, and faster browser rendering than theme overrides.
 * Drastically simpler (and more predictable) style targeting than with theme overrides.
 * Easy app integration – just serve CSS as a view rendered with theme variables.
 * Faster deploy – compile _one_ CSS asset that gets rendered at runtime, versus compiling `N` unique assets during deploy for each set of theme variables.

**Cons**

 * Involved setup process, and requires a highly-customized Sass workflow.
 * Theme values are post-processed, thus may not be utilized/transformed by Sass functions.

_While this workflow has much heavier process requirements, it works overall better at scale when building sizable applications._

# Process

## 1) Structure

First, we setup a sanctioned Sass file that defines all theme variable names mapped to their default values. For example:

**In *_theme_vars.scss*:**

```css
$theme-color: green;
$theme-font: 'Droid Sans';
```

**In *_other_vars.scss*:**

```css
$other-color: red;
$other-font: serif;
```

**In *main.scss*:**

```css
@import 'theme_vars';
@import 'other_vars';

.site {
  .theme {
    color: $theme-color;
    font-family: $theme-font;
  }

  .other {
    color: $other-color;
    font-family: $other-font;
  }
}
```

## 2) Insert field identifiers

Next, SassThematic will transform theme variables into a special literal field syntax. These fields are simply CSS identifiers (like `sans`, or `red`) that the Sass compiler ignores as a string value. These literal fields will pass our theme variables safely through the Sass compilation step. Note that [[restrictions apply|Theme-Template-Workflow#restrictions]] on how field literals may be used within your Sass source.

```css
@import 'theme_vars';
@import 'other_vars';

.site {
  .theme {
    color: ____theme-color____;
    font-family: ____theme-font____;
  }

  .other {
    color: $other-color;
    font-family: $other-font;
  }
}
```

Use SassThematic's `parseTemplateSass` method to generate these field literals, or better yet: just write your raw Sass source using this field syntax (and skip the pre-process step). If your target output format is always a template, then there is no practical value in masquerading template fields as Sass variables.

If you do choose to write your raw Sass source using these field identifiers, then you can safely omit all `@import '<theme_vars>';` statements, and configure the SassThematic engine using a JSON mapping of your variable names and their default values:

```
{
  "theme-color": "green",
  "theme-font": "'Droid Sans'"
}
```

## 3) Render

Now SassThematic sends the template-safe Sass string through the Sass compiler, rendering it into CSS. The resulting CSS will still have all field identifiers in place.

```css
.site .theme {
  color: ____theme-color____;
  font-family: ____theme-font____;
}
.site .other {
  color: red;
  font-family: serif;
}
```

## 4) Post-process

Finally, SassThematic post-processes these field literals into finished assets. Fields may be transformed into template interpolations for a template asset, and/or filled in with the original variable default values to generate a rendered CSS asset.

**Rendered as template:**

```css
.site .theme {
  color: <%= @theme[:theme_color] %>;
  font-family: <%= @theme[:theme_font] %>;
}
.site .other {
  color: red;
  font-family: serif;
}
```

**Rendered as CSS:**

```css
.site .theme {
  color: green;
  font-family: 'Droid Sans';
}
.site .other {
  color: red;
  font-family: serif;
}
```

Use SassThematic's `renderThemeTemplate` method to automate this task.

# Restrictions

Because template values are rendered at runtime _after_ CSS has been compiled, Sass may not utilize any theme variable in any context that requires a value. Thus, the following restrictions apply:

* Theme variables **may NOT be used inSass functions**.
* Theme variables **may NOT be used in math operations**.
* Theme variables **may NOT be used in interpolations**.

```scss
.invalid {
  // invalid Sass function argument:
  color: tint(____theme-color____, 10%);

  // invalid Sass math operation:
  margin: ____theme-size____ + 50;

  // invalid Sass interpolation:
  .#{ ____theme-name____ }-rule {
    color: red;
  }
}
```
When compiling templates, always think of theme variables as just _field placeholders_ that Sass observes in a very literal format (ie: a string). When planning your set of theme variables, simply include fields for transformed values, such as `theme-color-tint10`, to overcome these pre-compiler limitations.