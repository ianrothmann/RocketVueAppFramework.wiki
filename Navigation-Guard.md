There is a navigation guard available if the `rocket-framework-menu` component is used.

Use ` this.$navigationGuard.set()` to set it to a function that returns a boolean or a promise resolving a boolean. The boolean indicates whether navigation should take place.

For instance:

```javascript
 mounted() {
            this.$navigationGuard.set(()=>{
                if(!this.changed)
                    return true;
                return this.$dialog('Save changes?','Do you want to exit without saving?','30%',false,{
                    yes : 'Yes',
                    no : {label:'No',color:'accent'}
                }).then((result)=>{
                    return result==='yes';
                });
            });
        }
```

In the example above, if the data has not changed, it returns a true (meaning yes navigate), or a dialog that returns a promise resolving whether the user indicated `yes` to navigate away.

You may use it inside any component.