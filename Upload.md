## TODO
* VeeValidate Integration
* External Error

## Basic usage
* v-model to a files array
* Specify a URL that handles the upload
```html
 <rw-multi-file url="/examples/multiupload" v-model="files"></rw-multi-file>
```
### Extended
* Specify mime types in an array with the `accept` property
* `re-order` allows re-ordering of files. It reorders the array through v-model
* `max-num-files` specifies a maximum number of files
* `max-filesize-mb` specifies the maximum allowed file size
* `disabled` disables the uploader
* `label` Adds a header / label to the uploader

```html
 <rw-multi-file :accept="accept" label="Pictures"  re-order :max-num-files="5" url="/examples/multiupload" v-model="files" :max-filesize-mb="2"></rw-multi-file>
```
```javascript
accept : ['image/png','image/jpeg'],
files : [],
```

## Back end
* Works seamlessly with https://github.com/ianrothmann/LaravelRocketUpload
* Files are posted under the name `file` with individual ajax requests.