To get started, there needs to be an actual JSON file that the mod can read from to create the macro. In the config directory (this is usually `.minecraft/config`), a folder will be created called `movmacro`. This is where all files related to the mod need to be stored.

The actual file name of the macro doesn't matter as this will be specified in the file itself. Every macro must specify the fields: `inputs`, `name`, `enabled`, and `trigger`<sup name="a1">[1](#f1)</sup>.

JSON Format:
```
{
  "inputs": [
    // this is where all the individual inputs are made
  ],
  "name": "<name of macro>", // this will essentially be the id of the macro. no two macros can have the same name
  "enabled": <true|false>, // disabled macros will be skipped during loading
  "trigger": "<input>" // this is the keybind that will activate/run this macro. triggers don't have to be unique
}
```

<b id="f1">1</b> The trigger is the keybind to run the macro. This must be of the form `"<key>"` where `key` is a keyboard input (not including keypad, left/right keys i.e. left alt or right alt, num lock, caps lock, scroll lock, and print screen). 'enter', 'space', 'f11', '0', 'a', 'left' are examples of valid triggers