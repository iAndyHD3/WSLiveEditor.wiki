# ADD_OBJECTS Action
The ADD_OBJECTS action contains the following information:
* The type of action (ADD_OBJECTS)
* The objects to add (in object string format)
* Optional: The `close` key (close the connection after sending the message)

#### Example
```json
{
  "action": "ADD_OBJECTS",
  "objects": "1,1,2,60,3,90,57,1.9999",
  "close": true
}
```
This will add an object with the ID 1, at x=60, y=90 with the groups 1 and 9999, then close the connection.

You can learn about object string on [gddocs](https://wyliemaster.github.io/gddocs/#/resources/client/level-components/level-object?id=object-string). For the updated version, use the updated [gd-info-explorer](https://flowvix.github.io/gd-info-explorer/).