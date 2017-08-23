The map component can display a google map and (when in edit mode) drop a pin (connected to v-model). It also supports geocoding.

The map component takes the following properties:
* `mode`, which could be `edit` (default) or `view`.
* `value`, or v-model. It takes an object `{lat:xx,lng:xx}`
* `center` - a required property that sets the default center position when a value is not selected. It takes an object `{lat:xx,lng:xx}`.
* `height` - the height of the map (default is 300px).
* `label` - Displays a label at the top of the map
* `name` - Only required if using v-validate

To view:
```html
 <rw-map v-model="selected" :center="centerAt" mode="view">
 </rw-map>
```

To edit:

```html
 <rw-map v-model="selected" :center="centerAt" label="Location" v-validate="'required'" name="loc">
 </rw-map>
```
or a complete example:

```html
 <rw-map mode="edit" height="400px" v-model="selected" :center="centerAt" label="Location" v-validate="'required'" name="loc">
 </rw-map>
```

```javascript
        data : {
              centerAt : {
                 lat : -26.708690, lng:27.102725
              },
              selected : null
          },
```

## Vee-validate integration
You can just use the v-validate directive directly (like all rw-inputs). It will automatically display the errors.

## Events

### Input
The `@input` event returns an object

```javascript
{
 lat : xxx,
 lng : xxx
}
```

### Change
The `@change` event is similar to the `@input` event but also adds an `address` in the returned object which is the geocoded address of the marker.

```javascript
{
 lat : xxx,
 lng : xxx,
 address : xxx
}
```

## Viewport sizes
If the map is given a width 550 or larger, it will display a full info window, otherwise a `info` icon is displayed revealing information on click.

##Interaction
Initially, a right click places the marker. right clicking again on the marker removes it.