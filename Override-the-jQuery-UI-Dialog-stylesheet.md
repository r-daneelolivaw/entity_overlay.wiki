Use [libraries override](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme) in your custom theme.

Create a css/overrides/dialog.css in a the custom theme directory.

Then, in mytheme.info.yml, declare the override.

```
libraries-override:
  core/jquery.ui.dialog:
    css:
      component: assets/vendor/jquery.ui/themes/base/dialog.css: css/overrides/dialog.css
```


