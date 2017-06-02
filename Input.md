## Types of inputs

### Text
```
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
                ></rw-input>
```
### Password
```
                <rw-input
                        label="Password"
                        v-model="password"
                        password
                ></rw-input>
```
### Multi-line
```
                <rw-input
                        label="Some text"
                        v-model="name"
                        multiline
                        :rows="3"
                ></rw-input>
```
### Date
```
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
*  password
*  multiline
*  date
*  time
*  v-model
*  label
*  hint (by default shows only when focused, use "persistent-hint" to show permanently)
*  disabled
*  name
*  id
*  suffix
*  prefix
*  maxlength
*  counter (use with maxlength property)
*  prepend-icon (material icon name)
*  append-icon (material icon name)
*  autofocus
*  error (boolean to activate red error state)
*  error-text (use with error, contains the error message)

**The error and error text does not need to be used with vee-validate, see below**


## Integrated Vee-Validate
You can integrate Vee-Validate without having to manually set the error state or the error message. Just add the vee-validate directive.

```
                <rw-input
                        label="Integrated Vee-Validate"
                        v-model="email"
                        name="email"
                        v-validate="'required|email'"
                ></rw-input>
```
**Vee-Validate integrated inputs must have a name property**

 All other vee-validate directives/options are supported too.

```
                <rw-input
                        label="Integrated Vee-Validate"
                        v-model="email"
                        name="email"
                        v-validate="'required|email'"
                        data-vv-as="email address"
                ></rw-input>
```


