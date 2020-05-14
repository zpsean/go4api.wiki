- **\_null_key_**: Used for json path does not exist
```js
          "$(body).superKey": {
            "Equals": "_null_key_"
          }
```
- **\_null_value_**: Used for json path exists, but value is null
```js
          "$(body).superKey": {
            "Equals": "_null_value_"
          }
```
- **\_ignore_assertion_**: Used when want to ignore specific assertion for a case
```js
          "$(body).superKey": {
            "Equals": "_ignore_assertion_"
          }
```
- **\_\_keys_count_**: Used to count the keys (direct child keys) for a map or array
```js
          "$(body).superKey.__keys_count_": {
            "Equals": 5
          },
          "$(body).__keys_count_": {
            "Equals": 12
          }
```