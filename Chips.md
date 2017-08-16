## Usage
* Use the material colour palette modifiers (`primary`, `secondary` etc)
* Custom palette classes are also supported using `class=""`
* To make it dismissible, use the `close` boolean property
* The `value` determines whether it should show. @input is triggered on close click. You can v-model to a variable to toggle whether it is currently displaying.
```html
<rw-chip>Pill chip</rw-chip>
<rw-chip primary>Pill chip</rw-chip>
<rw-chip light class="orange">Pill chip</rw-chip>
<rw-chip :close="true">Pill chip</rw-chip>
<rw-chip :close="true" primary :value="show" @input="closed()">Primary chip with close</rw-chip>
<rw-chip :close="true" primary v-model="show">Primary chip with close</rw-chip>
```

## Avatars

### Image
```html
<rw-chip avatar="https://randomuser.me/api/portraits/men/35.jpg">Avatar chip</rw-chip>
```

### Text
```html
    <rw-chip text-avatar="RS" text-avatar-class="teal">Text Avatar Custom Colour</rw-chip>
    <rw-chip text-avatar="RS" text-avatar-class="info">Text Avatar Info Colour</rw-chip>
```
### Auto
It will automatically create the text avatar. Specify the full text in `text-avatar` and the max number of letters in `text-avatar-chars`. It supports up to 2 characters (space constraints). **Note that you still need to put the content you want to display in the body**, event if you have specified it in `text-avatar`.
```html
<rw-chip text-avatar="Ian Rothmann" :text-avatar-chars="2"><strong>Auto Initial Avatar</strong></rw-chip>
```

### Icon
* Material icons may be used
* To place on the right, use `icon-end`

```html
    <rw-chip icon="favorite" info>Icon chip</rw-chip>
    <rw-chip icon="favorite" light class="orange" icon-end>Icon chip</rw-chip>
```

