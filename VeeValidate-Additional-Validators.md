### Min and Max array length
You can now use `min_array_length:{number}` and `max_array_length:{number}` to validate custom components returning arrays in the `input` event. For instance, `rw-multi-file` and checkboxes, switch groups multiple selects.

### server:{route_resource_name},{column_name}

You can also use `server:{route_resource_name},{column_name}`. This code comes directly from VueBridge na drequires VueBridgeJs to be used.

```html
<rw-input v-validate="'required|email|server:unique_email,email'" label="Email"></rw-input>
```
On the server side (Laravel):
```php
 web.php
 Route::get('/examples/rocketforms/unique_email/{code}', 'Examples\ExampleController@unique_email')->name('unique_email');
 
 Controller:
 public function unique_email($code){
      return ['valid'=>false,'data'=>'The field is invalid. I am the server. You sent: '.$code];
 }
```
You have to return an array with `valid`=>true/false and the message in `data`.