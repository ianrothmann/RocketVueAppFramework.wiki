This element creates a multi-select group for radios.
* Specify `v-validate` to integrate v-validate. Alternatively, specify `error` and `error-text`.
* To use `v-validate` it should have a `name` property.
* Use `light` or `dark` or context modifiers `primary`, `secondary` etc.
* `v-model` syncs the selected value
* Add `rw-radio` on the inside. `label` and `true-value` should be specified. Do not specify `name` or `v-validate` on these elements.
 
```html
    <rw-radio-group name="hero" v-validate="'required'" v-model="groupValue" label="Gender" primary>
        <rw-radio
                label="Batman"
                true-value="Batman"
        ></rw-radio>
        <rw-radio
                label="Spiderman"
                true-value="Spiderman"
        ></rw-radio>
    </rw-radio-group>
```