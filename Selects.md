## Selects

### Single selects
```html
              <rw-select
                        name="input-1"
                        id="input1"
                        :label="'Hero'"
                        hint="Please select a superhero"
                        persistent-hint
                        disabled
                        search
                        :error="error"
                        error-text="Please select a valid hero"
                        v-model="selectedItem"
                        prepend-icon="favorite"
                        append-icon="favorite"
                        :items="selectItems"
                        item-value="heroid"
                        item-text="heroname"
                ></rw-select>
```

```javascript
 selectItems : [
                  {heroid:1,heroname:'Batman'},
                  {heroid:2,heroname:'Superman'},
                  {heroid:3,heroname:'Spiderman'}
              ],

```

**v-model outputs the value**

### Multiple selects

```html
                <rw-select
                        label="Multiple Select with Chips"
                        hint="Select multiple heroes"
                        :persistent-hint="true"
                        v-model="selectedItemsMulti"
                        name="hero"
                        :items="selectItems"
                        item-value="heroid"
                        item-text="heroname"
                        search
                        chips
                        multi
                ></rw-select>
```
**v-model outputs the an array of the values, for example: [ 2, 1 ]**

Properties:

*  item-value="" (by default **id**)
*  item-text="" (by default **text**)
*  search (makes the select searchable)
*  chips  (uses chips instead of plain text)

## Integrated VeeValidate

```html
                <rw-select
                        label="Select"
                        v-model="selectedItemsMulti"
                        name="hero"
                        v-validate="'required'"
                        :items="selectItemsDefault"
                ></rw-select>
```

Errors and messages will be shown automatically, for more info, see documentation on inputs. You can use any VeeValidate directive on the select.