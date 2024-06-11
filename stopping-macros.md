Stopping macros is of the macro type "stop" or "stop_all" (if the type is `stop_all', there is no `id` field). This field must specify `delay` and `id`.

JSON Format:
```json
"inputs": [
  "...": "...",
  {
    "macro_type": "<stop|stop_all>",
    "delay": <delay in ticks>,
    "id": <id of input to stop>
  }
]
```