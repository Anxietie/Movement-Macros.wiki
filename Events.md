Events are of the macro type `event` and must specify the fields: `event_type`, `macro`, and `fire_mode`.

JSON Format:
```json
"inputs": [
  "...": "...",
  {
    "macro_type": "event",
    "event_type": "<player_land|player_jump>",
    "macro": "<name of macro to run once event is fired>"
    "fire_mode": "<once|manual|repeat>"
  }
]
```

Optional Fields:
