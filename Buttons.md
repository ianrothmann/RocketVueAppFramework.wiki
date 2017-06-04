Wraps v-btn. The api is similar to https://vuetifyjs.com/components/buttons

Except that **Icon takes a string with the icon name**

```html
 <rw-btn primary floating icon="menu">Test</rw-btn>
```

## Input properties
* Loading automatically disables the button and creates a loader, very nice vuetify feature.
* floating creates a Floating Action Button
* icon takes the icon string name
* small and large control the size
* Context modifiers (primary, secondary etc) and class="material_color" are also supported.

```javascript          
            block: Boolean,
            default: Boolean,
            flat: Boolean,
            floating: Boolean,
            icon: String,
            large: Boolean,
            loading: Boolean,
            outline: Boolean,
            ripple: {
                type: [Boolean, Object],
                default: true
            },
            round: Boolean,
            small: Boolean,

```