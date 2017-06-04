### Usage
* The true-value is the value the radio button gives the bounded variable when selected
* Only label and true-value is required 
```html
    <rw-radio
            v-validate="'required'"
            label="Radio 1"
            name="Name"
            v-model="temp"
            true-value="Batman"
    ></rw-radio>
    <rw-radio
            v-validate="'required'"
            label="Radio 2"
            name="Name"
            v-model="temp"
            true-value="Superman"
    ></rw-radio>
```

### VeeValidate Integration
* v-validate could be specified with validations (usually only required is viable)
* The error message automatically displays in the component
* Any other v-validate directives could be used on the component
* Radios must have the name property specified to use v-validate