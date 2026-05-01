# REPLACE_LEVEL_STRING Action
The REPLACE_LEVEL_STRING action contains the following information:
* The type of action (REPLACE_LEVEL_STRING)
* The level string
* Optional: The `close` key (close the connection after sending the message)

#### Example
```json
{
  "action": "REPLACE_LEVEL_STRING",
  "levelString": "kS38,1_40_2_125_3_255_11_255_12_255_13_255_4_-1_6_1000_7_1_15_1_18_0_8_1|,kA13,0;1,914,2,105,3,45,155,1,31,SGVsbG8sIFdvcmxkIQ==;",
  "close": true
}
```

It is formatted as follows
{level_start};{object_string}


Check the following for more info

- [Level start docs](https://boomlings.dev/resources/client/level-components/level-start#level-start-object)
- [Object string docs](https://boomlings.dev/resources/client/level-components/level-string#object-string)
- [Updated object properties](https://flowvix.github.io/gd-info-explorer/).