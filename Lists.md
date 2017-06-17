
## Usage

```html
            <rw-list no-ripple dividers v-model="selected2">
                <rw-list-item title="Item title 1">
                    This is some content for a subtitle.
                </rw-list-item>
                <rw-list-item disabled title="Item title 1">
                    This is some content for a subtitle.
                </rw-list-item>
                <rw-list-item id="item3" title="Item title 1">
                    This is some content for a subtitle.
                </rw-list-item>
            </rw-list>
```

or with groups, headers and dividers

```html
          <rw-list v-model="selected">
                <rw-list-header>Header</rw-list-header>
                <rw-list-item id="item1" title="Item title 1">
                    This is some content for a subtitle.
                </rw-list-item>

                <rw-list-group title="List Group" icon="directions_run">
                    <rw-list-item id="subitem1" title="Item title 3" icon="favorite">
                        This is some content for a subtitle.
                    </rw-list-item>
                    <rw-list-item title="Item title 1">
                        This is some content for a subtitle.
                    </rw-list-item>
                    <rw-list-item title="Item without subtitle"></rw-list-item>
                </rw-list-group>
                <rw-list-divider></rw-list-divider>
                <rw-list-header>Another</rw-list-header>
                <rw-list-item title="Item title 2" icon="school" icon-end>

                </rw-list-item>
                <rw-list-item title="Google" icon="favorite" href="http://google.com">
                    This item is a link
                </rw-list-item>
                <rw-list-item @click="itemClicked($event)" title="Item title 3" icon="healing">
                    This item is selected
                </rw-list-item>

            </rw-list>
```


### V-model
V-model is connected to the id of the selected list item. Each rw-list-item should have an id property if v-model is used. 

### Click handler
@click is used, not @click.native

### Properties

#### rw-list
* compact (self-explanatory)
* large (3 lines)
* no-ripple (ripple is active on all items by default)
* dividers (puts dividers between items)

#### rw-list-group
* title=""
* icon="material_icon_name"
#### rw-list-item
* title=""
* icon="material_icon_name" (this puts an icon in the beginning)
* icon-end="material_icon_name" (this puts an icon at the end)
* id=""
* disabled
* href="" (link somewhere)
* The default slot is used for the subtitle / text.
* avatar="avatar_url"
* avatar-end (puts the avatar at the end)

##### Icon and Avatar
* Icon is placed start by default if only icon is specified
* Avatar is also placed start by default if only avatar is specified
* If both icon and avatar is specified, avatar will be start, icon will be end
* If avatar-end is specified, icon will be start, avatar will be end

```html
<rw-list no-ripple dividers v-model="selected2">
                <rw-list-item title="Item title 1" avatar="https://randomuser.me/api/portraits/women/66.jpg">
                    This is some content for a subtitle.
                </rw-list-item>
                <rw-list-item avatar-end disabled title="Item title 1" avatar="https://randomuser.me/api/portraits/women/65.jpg">
                    This is some content for a subtitle.
                </rw-list-item>
                <rw-list-item id="item3" icon="menu" title="Item title 1" avatar="https://randomuser.me/api/portraits/women/67.jpg">
                    This is some content for a subtitle.
                </rw-list-item>
                <rw-list-item avatar-end id="item4" icon="menu" title="Item title 1" avatar="https://randomuser.me/api/portraits/women/67.jpg">
                    This is some content for a subtitle.
                </rw-list-item>
            </rw-list>

```

### Custom content
When you want to inset content like text inputs. Use the `custom` property of `rw-list-item`.

```html
  <rw-list dividers>
    <rw-list-item custom>
      <rw-input placeholder="Search" prepend-icon="search" full-width></rw-input>
    </rw-list-item>
   </rw-list>
```
