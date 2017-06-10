### Basic usage

* Optionally specify `min` and `max` properties (default 0 to 100)
* `v-model` binds the selected value
* `label` adds text in front of the slider
* `thumb-label` displays the value on the drag handle
* `step` controls the step (currently broken due to Vuetify bug)

```html
<rw-slider label="Label" thumb-label :min="0" :max="100" v-model="value"></rw-slider>
```

### Icons
* Use `append-icon` or `prepend-icon`

### Manual errors
* Use boolean `error` and `error-text` properties

## VeeValidate integration
Similar to inputs, `v-validate` error messages are automatically integrated. Only use the `v-validate` directive.

```html
<rw-slider label="Error" name="slider" v-validate="'min_value:30'"></rw-slider>
```