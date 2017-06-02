## Tabs

```
            <rw-tabs v-model="activeTab">
                <rw-tab title="My tab" icon="favorite">
                    Content here
                </rw-tab>

                <rw-tab id="tab2" title="My tab 2" icon="favorite">
                    Content here
                </rw-tab>
            </rw-tabs>
```

### Properties
#### rw-tabs
* v-model="" (to control active tab, linked to rw-tab id property)
* grow
* centered
* scroll-bars (for scrolling content)

#### rw-tab
* title="Title here"
* icon="material_icon" (https://material.io/icons/)
* id="id"
* active="true" to manually control active state if not using v-model
