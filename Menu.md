Menu comes with its own activator and takes a rw-list for the items. It is supported in three ways.

### Icon
Any https://material.io/icons/ icon could be used.

```html
            <rw-menu icon="more_vert" dark>
                <rw-list>
                    <rw-list-item title="Item title 1"></rw-list-item>
                    <rw-list-item disabled title="Item title 2"></rw-list-item>
                    <rw-list-item id="item3" title="Item title 3"></rw-list-item>
                </rw-list>
            </rw-menu>
```

### Text

```html
           <rw-menu title="Menu 1" dark>
                <rw-list>
                    <rw-list-item title="Item title 1"></rw-list-item>
                    <rw-list-item disabled title="Item title 2"></rw-list-item>
                    <rw-list-item id="item3" title="Item title 3"></rw-list-item>
                </rw-list>
            </rw-menu>
```

### Custom activator
Any custom activator could be used within the **activator slot**. Icon and title properties will be ignored.
```html
           <rw-menu offset-y>
                <v-btn primary light slot="activator">Dropdown</v-btn>
                <rw-list>
                    <rw-list-item title="Item title 1" @click="clicked($event)"></rw-list-item>
                    <rw-list-item disabled title="Item title 2"></rw-list-item>
                    <rw-list-item id="item3" title="Item title 3"></rw-list-item>
                </rw-list>
            </rw-menu>

```

## Events
Please note that on lists @click is used an not @click.native.

## Properties
The following properties are supported, please see Vuetify documentation for more info.
* dark : Boolean,
* icon : String,
* lazy : Boolean,
* title : String,
* offsetX: Boolean,
* offsetY: Boolean,
* disabled: Boolean,
* left: Boolean,
* right: Boolean,
* top: Boolean,
* bottom: Boolean,
* origin : String
