Use `rw-accord` and `rw-accord-panel` to create an accordion. 
```html
    <rw-accord>
        <rw-accord-panel title="Regular item">This is the content</rw-accord-panel>
        <rw-accord-panel title="Panel with class applied to inner" inner-class="grey lighten-3">This is the content</rw-accord-panel>
        <rw-accord-panel title="Regular item with no inner padding" full>This is the content</rw-accord-panel>
        <rw-accord-panel title="Panel with class applied to outer" class="grey lighten-3">This is the content</rw-accord-panel>
        <rw-accord-panel title="Open Panel" v-model="opened">This is the content</rw-accord-panel>
        <rw-accord-panel title="Regular item" icon="favorite">This is the content</rw-accord-panel>
    </rw-accord>

```

### About `rw-accord`:
** It automatically closes the panels, only displaying one open panel at a time. To override this behaviour, use the `stay-open` property

```html
<rw-accord stay-open>
    <rw-accord-panel title="Item 1">This is the content</rw-accord-panel>
</rw-accord>
```

### About `rw-accord-panel`

** To quickly specify accordions you can use the `title` and `icon` attributes on `rw-accord-panel` and place your content inside. 
** It automatically puts padding inside your panel. If you do not want the padding, use the `full` property.
** `class` adds the class to the title/header part, `inner-class` adds a class to the inner panel. **inner-class only works when `full` is not specified**

### Rich content in the header panel
** Do not specify the `title` attribute
** Use the header slot with a div inside `rw-accord-panel`

```html
<rw-accord>
        <rw-accord-panel  v-for="(item,i) in 5" :key="i" :value="item === 2">
            <div slot="header"><v-icon>favorite</v-icon>Item <strong>{{ item }}</strong></div>
            Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
        </rw-accord-panel>
    </rw-accord>
```



