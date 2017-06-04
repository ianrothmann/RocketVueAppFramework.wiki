### Usage
* Switches and checkboxes have the exact same API
* They could be bounded to single variables or arrays.
* The true-value is the value the checkbox button gives the bounded variable (or adds to the array) when selected
* Only v-model, label and true-value is required 
* The context modifiers may also be used (primary, secondary etc)
```html
    <rw-checkbox primary
                 v-validate="'required'"
                 data-vv-as="terms and conditions"
                 name="tc"
                 label="I accept the terms and conditions"
                 v-model="temp"
                 true-value="accept"
    ></rw-checkbox>

    <rw-switch primary
                 v-validate="'required'"
                 data-vv-as="terms and conditions"
                 name="tc"
                 label="I accept the terms and conditions"
                 v-model="temp"
                 true-value="accept"
    ></rw-switch>
```

### VeeValidate Integration
* v-validate could be specified with validations (usually only required is viable)
* The error message automatically displays in the component
* Any other v-validate directives could be used on the component
* Checkboxes must have the name property specified to use v-validate
* A typical use case is accepting terms and conditions, or determining that at least one value was selected in a group.