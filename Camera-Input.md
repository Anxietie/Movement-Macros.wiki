Camera inputs are of the macro type "camera". The only camera input available is to change the client's yaw. This input must specify `delay` and one of either `angle` or `angles`.

When using the `angles` field, a file is specified rather than an angle. Acceptable files must be of the `.macro` file extension. See [this example](https://github.com/Anxietie/Movement-Macros/blob/1.20.4/src/main/resources/example/example.macro).

JSON Format:
```json
"inputs": [
  "...": "...",
  {
    "macro_type": "camera",
    "angle": <float>,
    "angles": <.macro file identifier>,
    "delay": <delay in ticks>
  }
]
```

<br>
<br>


<b name="f1"><sup>[1]</sup></b> The `angle` field specifies the yaw to *add* to the client's initial yaw

<b name="f2"><sup>[2]</sup></b> The `angles` field specifies the *name* of a .macro file found in the .macro file's header created by the user. Similarly to the `angle` field, this file specifies a series of floats to *add* to the initial yaw per tick

