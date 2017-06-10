* Use the color modifiers `primary`, `secondary` etc.
* It automatically adds the appropriate icon
* `value` or `v-model` controls the display state

```html
    <rw-alert success :value="true">This is a success message</rw-alert>
    <rw-alert warning :value="true">This is a warning message</rw-alert>
    <rw-alert error :value="true">This is a error message</rw-alert>
    <rw-alert info :value="true">This is a info message</rw-alert>
    <rw-alert primary :value="true">This is a primary message</rw-alert>
```

To override the icon
```html
 <rw-alert info icon="favorite" :value="true">This is an info message with a custom icon</rw-alert>
```

### Dismissible
Auto dismiss kicks in any time the `value` changes to true.

```html
 <rw-alert :dismiss="true" error :value="true">This is a dismissable error message</rw-alert>
    <rw-alert :dismiss="true" error :value="showAlert" :dismiss-after="3000">This message will dismiss after 3000ms any time the value is set to true</rw-alert>
```
