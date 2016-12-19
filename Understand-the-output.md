An output from arduinint looks like this:
```json
{
  "io": [
    {
      "time": 0,
      "value": [
        {
          "pin": 0,
          "mode": 1,
          "value": 0,
          "forced": false
        },
        {
          "pin": 1,
          "mode": 0,
          "value": 0,
          "forced": false
        }
      ]
    },
    {
      "time": 5,
      "value": [
        {
          "pin": 0,
          "mode": 1,
          "value": 1,
          "forced": false
        },
        {
          "pin": 1,
          "mode": 0,
          "value": 1,
          "forced": false
        }
      ]
    }
  ]
}
```
The [.ino code](https://github.com/charlesvdv/arduinint/blob/master/tests/test_input_read/test.ino) and the [configuration](https://github.com/charlesvdv/arduinint/blob/master/tests/test_input_read/config.json) can be found on the *tests* folder. The command to get this output was:
```bash
./arduinint interpret -c tests/test_input_read/config.json tests/test_input_read/test.ino
```
## Analisys of the output

First we see that we have an *io* key. This key means that the object above are information about digital io pins. Another key on the root of the JSON can be *error*. This key mean that an error happened while interpreting. 

In the *io* object, we have an array of pins' data at each time (in microseconds) when a pin changed. In each time, we have an array of pin information about what changed since the last update. The *pin*, *mode* and *value* data are quite understandable. If the *force* key was set to true, this means that the user didn't set the value, the configuration has set it.