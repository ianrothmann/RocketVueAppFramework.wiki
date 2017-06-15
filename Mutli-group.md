This element creates a multi-select group for checkboxes or switches.
* Specify `v-validate` to integrate v-validate. Alternatively, specify `error` and `error-text`.
* To use `v-validate` it should have a `name` property.
* Use `light` or `dark` or context modifiers `primary`, `secondary` etc.
* `v-model` contains array of selected values
* Add `rw-checkbox` or `rw-switch` on the inside. `label` and `true-value` should be specified. Do not specify `name` or `v-validate` on these elements.
 
```html
 <rw-multi-group v-validate="'required'" name="heroes" v-model="names"  label="Select your favourite heroes" primary>
        <rw-checkbox
                     label="Batman"
                     true-value="Batman"
        ></rw-checkbox>

        <rw-checkbox
                     label="Wonderwoman"
                     true-value="Wonderwoman"
        ></rw-checkbox>
        <rw-switch
                label="Wonderwoman"
                true-value="Wonderwoman"
        ></rw-switch>
    </rw-multi-group>
```