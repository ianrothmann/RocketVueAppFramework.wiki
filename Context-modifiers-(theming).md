Many of the components can receive context modifiers. These are connected to the Vuetify theme specified

* primary
* secondary
* error
* warning
* info
* accent

For example:

```html
<rw-card primary></rw-card>
<rw-card info></rw-card>
```

The colors are specified in your app.styl file:
```stylus
$theme := {
  primary: $blue.darken-2
  accent: $blue.accent-2
  secondary: $grey.darken-3
  info: $blue.base
  warning: $amber.base
  error: $red.base
  success: $green.base
}
```
