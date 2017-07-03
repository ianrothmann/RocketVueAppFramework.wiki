Labels render values similar to text inputs. If you want to render rich content, put it in the slot. For any formatting, use the `value` property.

It automatically displays all sorts of values, arrays, files and images.

```html
       <rw-label label="Slotted">This is some <strong>slotted</strong> content</rw-label>

       <rw-label label="Compact Date" date="compactdate" :value="'2017-09-09 08:12:22'"></rw-label>
       <rw-label label="Compact Date and Time" date="compactdatetime" :value="'2017-09-09 08:12:22'"></rw-label>
       <rw-label label="Date" date="date" :value="'2017-09-09 08:12:22'"></rw-label>
       <rw-label label="Time" date="time" :value="'2017-09-09 08:12:22'"></rw-label>

       <rw-label label="Currency" currency="USD" :value="'1560.323232323'"></rw-label>
       <rw-label label="Decimals" :decimals="3" :value="'1560.323232323'"></rw-label>

       <rw-label label="Multi-value bullets" :value="valueArr"></rw-label>
       <rw-label label="Multi-value bullets with formatting" currency="R" :value="numberArr"></rw-label>
       <!--  (works only with bullets but with any formatting, date currency or number) -->


       <rw-label label="Multi-value separator" separator=", " :value="valueArr"></rw-label>

       <rw-label label="File" file="file" :value="file"></rw-label>
       <!-- You may override the url and originalfilename properties by specifying file-url-col and file-name-col properties -->
       <rw-label label="File" file="file" :value="file" file-url-col="url" file-name-col="originalfilename"></rw-label>


       <rw-label label="Files" file="file" :value="files"></rw-label>

       <rw-label label="Image" file="image" :value="img"></rw-label>
       <rw-label label="Images" file="image" :value="images"></rw-label>

```


```javascript
          data : {
            valueArr : ['Spiderman','Superman','Wonderwoman'],
            numberArr : [1211,2222,154],
            file : {url:'https://unsplash.it/800/600','originalfilename':'My File'},
            img : {url:'https://unsplash.it/64?random','originalfilename':'My File'},
            files : [{url:'https://unsplash.it/800/600','originalfilename':'My File 1'},{url:'https://unsplash.it/800/600?random','originalfilename':'My File 2'},{url:'https://unsplash.it/800/600?random','originalfilename':'My File 3'}], images : [{url:'https://unsplash.it/800/600','originalfilename':'My File 1'},{url:'https://unsplash.it/800/600?random','originalfilename':'My File 2'},{url:'https://unsplash.it/800/600?random','originalfilename':'My File 3'}],

          },

```

It is also possible to provide an object or an array of objects and specify `value-prop` to render a specific property of the object.

```html
  <rw-label label="Object" :value="obj" value-prop="valueName"></rw-label>
  <rw-label label="Multi-value bullets with object" :value="valueArrOfObjects" value-prop="valueName"></rw-label>
```