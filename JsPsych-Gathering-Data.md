


```javascript
  jsPsych.init({
    timeline: [trial_1, trial_2, trial_3, trial_4],
    on_finish: function() {
        jsPsych.data.displayData();
      },
    default_iti: 250

  });
```
Displays the following

```
[
...
	{
		"rt": 79.10000000265427,
		"stimulus": "../img/sad_face_2.jpg",
		"key_press": 89,
		"trial_type": "image-keyboard-response",
		"trial_index": 1,
		"time_elapsed": 1005,
		"internal_node_id": "0.0-1.0"
	},
	{
		"rt": 79.49999999982538,
		"stimulus": "../img/happy_face_2.jpg",
		"key_press": 78,
		"trial_type": "image-keyboard-response",
		"trial_index": 2,
		"time_elapsed": 1084,
		"internal_node_id": "0.0-2.0"
	},
...
]
```

