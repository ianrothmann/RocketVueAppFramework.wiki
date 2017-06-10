The pager component receives:
```javascript
 props : {
            length : Number,
            value : Number,
            disabled : Boolean
        }
```
Use it like this:

```html
<rw-pager :length="numPages" v-model="page"></rw-pager>
```
