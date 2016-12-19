# Configuration

The configuration allow you to change the interpretation mode of arduinint. The configuration is a simple JSON with various key/value.

## Basic configuration

The simplest configuration possible is just a key/value that give the board type to the interpreter. Supported boards are in the [README](https://github.com/charlesvdv/arduinint). The configuration looks like:
```json
{
    "board": "uno"
}
```
The *board* is the only key that is required in the configuration.

## Time configuration

In case, you want to interpret the .ino code for a given time and with a given accuracy you can easily change those options like:
```json
{
    "board": "uno",
    "running_time": 1000000,
    "increment_time": 1000
}
```
The *running_time* key decide the max time that the interpret is running.
The *increment_time* decide the accuracy of the interpretation by running each loop by this time increment.
**ALL TIME ARE IN MICROSECONDS**. This means in the example above the running time is 1 second and the increment time is 1 millisecond.

## IO events configuration

The interpreter should know which and when a pin is setted high or low. An IO event is exactly that. You can configure the IO events like this:
```json
{
    "board": "uno",
    "io_events": [
        {
            "time": 0,
            "pin": 0,
            "value": 1
        },
        {
            "time": 1000,
            "pin": 0,
            "value": 0
        }
    ]
}
```
The *io_events* is a list of events that the interpreter will use execute before executing the *loop()* function. An io event is an object that has a *time*, a *pin* and a *value key. The *time* value is the time at which the io event should be executed. The *pin* value is the pin that will be changed and the *value* value is the value of this pin. A *value* can take two values:
- 1 -> HIGH
- 0 -> LOW

Be careful that arduino board don't have a infinite amount of IO pin. Always check if your io pin is valid.