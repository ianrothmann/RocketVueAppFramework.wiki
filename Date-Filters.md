There are some standard date filters available. You can use it as follows:
```html
:value="'2017-09-09 08:12:22' | rdate('compactdate')"
```

The following parameters are supported:
* `compactdate` = "9 Sep '17"
* `compactdatetime` = "9 Sep '17, 8:12am"
* `date` = "9 September 2017"
* `time` = "8:12am"
* `datetime` = "9 September 2017, 8:12am"

** The input MUST be in MySQL standard format YYYY-MM-DD HH:mm:ss, for example '2017-09-09 21:12:22' **
