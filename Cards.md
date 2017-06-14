## Basic usage

```html
 <rw-card title="My title" title-icon="favorite">
        The title property is used on the card if it should only contain a title. This is the content.
 </rw-card>
```

### With context modifiers / colors
Context modifiers could be used:
* Primary, secondary, info, warning, error
* The fill option fills the entire card, without it only the title bar is filled
* Light or dark could also be used for font coloring
* You can use any material color in the palette (see vuetify colors), by specifying class="color", for instance class="brown". If you use the class="" for color, you must use fill too. Using the class="" on the card element fills the entire card.
* `title-icon` adds an icon before the title

```html
 <rw-card title="My title" primary fill light>
        The title property is used on the card if it should only contain a title. This is the content.
 </rw-card>
```

### Advanced title bar
If a more complex title bar is needed, use rw-card-title and specify the title property there. You can color the bar with context modifiers (such as primary/secondary etc.) or class="". The specified elements will be packed in on the right.
```html
 <rw-card>
        <rw-card-title title="This is a title" primary>
           <rw-btn flat>Button</rw-btn>
            <rw-menu icon="more_vert"  bottom left origin="top right">
                <rw-list>
                    <rw-list-item title="Item title 1"></rw-list-item>
                    <rw-list-item disabled title="Item title 2"></rw-list-item>
                    <rw-list-item id="item3" title="Item title 3"></rw-list-item>
                </rw-list>
            </rw-menu>
        </rw-card-title>
Content Here      
    </rw-card>
```

### Actions
You can add an action bar below by using rw-card-actions.
* Divider is optional and inserts a horizontal rule before the title bar
* Use context modifiers (primary, secondary etc.) to color. class="" is also supported for other colors form the material palette.
* By default items are packed right. Using the rw-spacer puts elements left (before spacer) and right (after spacer)
```html
    <rw-card title="Title">
     Content
        <rw-card-actions divider>
            <rw-btn flat>OK</rw-btn>
            <rw-spacer></rw-spacer>
            <rw-btn flat>More</rw-btn>
        </rw-card-actions>
    </rw-card>
```

### Image
You can specify img and img-height to add an image to the card. If the title is not present the image will be at the top for that classic material look.

 <rw-card secondary fill title="This is a title" img="https://vuetifyjs.com/static/doc-images/cards/space.jpg" img-height="300px">
        <span class="subheading">Rocket - </span>
        This is the content
        <rw-card-actions>
            <rw-btn flat>OK</rw-btn>
            <rw-spacer></rw-spacer>
            <rw-btn flat>More</rw-btn>
        </rw-card-actions>
    </rw-card>

### Horizontal cards

```html
 <rw-card horizontal title="Title ignored" light fill class="brown" img="https://vuetifyjs.com/static/doc-images/cards/hotel.jpg" img-height="130px">
        This is the content
        <rw-card-actions class="brown darken-2" light>
            <rw-btn flat>
                <rw-icon>directions</rw-icon>Directions
            </rw-btn>
        </rw-card-actions>
    </rw-card>
```
or right hand image, using img-right.

```html
 <rw-card img-right horizontal title="Title ignored" light fill class="brown" img="https://vuetifyjs.com/static/doc-images/cards/hotel.jpg" img-height="130px">
        This is the content
        <rw-card-actions class="brown darken-2" light>
            <rw-btn flat>
                <rw-icon>directions</rw-icon>Directions
            </rw-btn>
        </rw-card-actions>
    </rw-card>
```
### Other options
* raised to elevate the card
* hover to create a mouse hover effect

```html
    <rw-card hover title="Hover Card">
        This is content
    </rw-card>
```