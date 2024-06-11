Movement inputs are of the macro type `movement` and include jumping, any WASD input, sneaking, and sprinting. Every movement input must specify `movement_type`, `press_type`, `delay`, and `duration`. However, there are optional fields.

Inputs can be ran in parallel with other inputs (i.e. left and forward can be held at the same time). Knowing how to chain multiple movement inputs together can be very powerful.

JSON Format:
```json
{
  "macro_type": "movement",
  "movement_type": "<left|right|forward|back|jump|sneak|sprint>"
  "press_type": "<tap|hold_duration|hold>"
  "delay": <delay in ticks>
  "duration": <duration in ticks>
}
```

