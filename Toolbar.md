* side-icon creates the left hand burger icon for menus, it works with the @side-icon-click event
* Toolbar items are packed on the right. rw-spacer could also be used in between.
* active controls whether the item is selected/active.
* Menus are also supported.

```html
<rw-toolbar title="Toolbar" side-icon @side-icon-click="toggle=!toggle">
                    <rw-toolbar-item text="Home" :active="true"></rw-toolbar-item>
                    <rw-toolbar-item hint="Home" :active="false" icon="list"></rw-toolbar-item>
                    <rw-menu icon="more_vert">
                        <rw-list>
                            <rw-list-item title="Item title 1"></rw-list-item>
                            <rw-list-item disabled title="Item title 2"></rw-list-item>
                            <rw-list-item id="item3" title="Item title 3"></rw-list-item>
                        </rw-list>
                    </rw-menu>
                </rw-toolbar>
```