## Types of inputs

### Text
```html
                <rw-input
                        name="input-1"
                        id="input1"
                        autofocus
                        :label="'Name'"
                        hint="Please enter your full name"
                        :persistent-hint="true"
                        :error="error"
                        error-text="Please enter a valid name"
                        v-model="name"
                        prepend-icon="favorite"
                        append-icon="favorite"
                        prefix="$"
                        suffix="@gmail.com"
                        @click.native="clicked($event)"
                        @input="input($event)"
                        @focus="focus($event)"
                        @blur="blurred($event)"
                        @change="changed($event)"
                ></rw-input>
```
### Password
```html
                <rw-input
                        label="Password"
                        v-model="password"
                        password
                ></rw-input>
```
### Multi-line
```html
                <rw-input
                        label="Some text"
                        v-model="name"
                        multiline
                        :rows="3"
                ></rw-input>
```
### Date
```html
                <rw-input
                        label="Date"
                        date
                        :value="'2017-01-01'"
                ></rw-input>
```
### Time
```
                <rw-input
                        label="Time"
                        time
                        :value="'16:03:12'"
                ></rw-input>

```

## Properties
Properties to indicate type
*  password
*  multiline
*  date
*  time

*  v-model="variable"
*  label=""
*  placeholder="" (use placeholder instead of label if you don't want the flowing label effect, like a search bar)
*  hint="" (by default shows only when focused, use ':persistent-hint="true"' to show permanently)
*  disabled
*  name=""
*  id=""
*  suffix=""
*  prefix=""
*  maxlength="20"
*  counter (use with maxlength property)
*  prepend-icon="icon_name" (material icon name)
*  append-icon="icon_name" (material icon name)
*  autofocus
*  error="true|false" (boolean to activate red error state)
*  error-text="Error message" (use with error, contains the error message)

**The error and error text does not need to be used with vee-validate, see below**


## Integrated Vee-Validate
You can integrate Vee-Validate without having to manually set the error state or the error message. Just add the vee-validate directive.

```html
                <rw-input
                        label="Integrated Vee-Validate"
                        v-model="email"
                        name="email"
                        v-validate="'required|email'"
                ></rw-input>
```
**Vee-Validate integrated inputs must have a name property**

 All other vee-validate directives/options are supported too.

```html
                <rw-input
                        label="Integrated Vee-Validate"
                        v-model="email"
                        name="email"
                        v-validate="'required|email'"
                        data-vv-as="email address"
                ></rw-input>
```


