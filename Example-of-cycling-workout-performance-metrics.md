# Cycling Workout Performance Metrics

This page shows a compact live sample returned by `GetWorkoutMetricsById(...)`
and a smaller parsed example from `ParseMetricsData(...)`. It preserves the
structure, units, and segment flow of the real response while redacting
identity-bearing fields and truncating large arrays.

Redaction rules used here:
- IDs are replaced with placeholders like `<workout_id>` and `<segment_id>`.
- Long metric arrays are shortened with `...`.
- Public ride/instructor names are left intact when they are part of the API
  payload.

Live sample return:

```python
{
    "average_summaries": [
        {"display_name": "Avg Output", "display_unit": "watts", "value": 118, "slug": "avg_output"},
        {"display_name": "Avg Cadence", "display_unit": "rpm", "value": 92, "slug": "avg_cadence"},
    ],
    "duration": 1200,
    "has_apple_watch_metrics": False,
    "is_class_plan_shown": True,
    "is_location_data_accurate": None,
    "location_data": [],
    "metrics": [
        {
            "average_value": 118,
            "display_name": "Output",
            "display_unit": "watts",
            "max_value": 159,
            "slug": "output",
            "values": [72, 87, 86, 100, 127, 131, "..."],
        },
        {
            "average_value": 92,
            "display_name": "Cadence",
            "display_unit": "rpm",
            "max_value": 101,
            "slug": "cadence",
            "values": [95, 95, 95, 95, 97, 98, "..."],
        },
        {
            "average_value": 37,
            "display_name": "Resistance",
            "display_unit": "%",
            "max_value": 42,
            "slug": "resistance",
            "values": [30, 32, 32, 34, 37, 37, "..."],
        },
    ],
    "performance_graph_available": True,
    "seconds_since_pedaling_start": [1, 51, 101, 151, 201, 251, "..."],
    "segment_list": [
        {
            "id": "<segment_id>",
            "length": 240,
            "start_time_offset": 0,
            "metrics_type": "cycling",
            "name": "Warm Up",
        },
        {
            "id": "<segment_id>",
            "length": 900,
            "start_time_offset": 240,
            "metrics_type": "cycling",
            "name": "Cycling",
        },
        {
            "id": "<segment_id>",
            "length": 60,
            "start_time_offset": 1140,
            "metrics_type": "cycling",
            "name": "Cool Down",
        },
    ],
}
```

```python
{
    "average_summaries": [
        {
            "display_name": "Avg Output",
            "display_unit": "watts",
            "slug": "avg_output",
            "value": 165,
        },
        {
            "display_name": "Avg Cadence",
            "display_unit": "rpm",
            "slug": "avg_cadence",
            "value": 84,
        },
        {
            "display_name": "Avg Resistance",
            "display_unit": "%",
            "slug": "avg_resistance",
            "value": 46,
        },
        {
            "display_name": "Avg Speed",
            "display_unit": "mph",
            "slug": "avg_speed",
            "value": 19.8,
        },
    ],
    "duration": 2700,
    "has_apple_watch_metrics": False,
    "is_class_plan_shown": True,
    "is_location_data_accurate": None,
    "location_data": [],
    "metrics": [
        {
            "average_value": 165,
            "display_name": "Output",
            "display_unit": "watts",
            "max_value": 223,
            "slug": "output",
            "values": [138, 120, 122, 121, 148, 155, "..."],
        },
        {
            "average_value": 84,
            "display_name": "Cadence",
            "display_unit": "rpm",
            "max_value": 120,
            "slug": "cadence",
            "values": [98, 99, 101, 99, 112, 111, "..."],
        },
        {
            "average_value": 46,
            "display_name": "Resistance",
            "display_unit": "%",
            "max_value": 56,
            "slug": "resistance",
            "values": [39, 36, 36, 36, 36, 37, "..."],
        },
        {
            "average_value": 19.8,
            "display_name": "Speed",
            "display_unit": "mph",
            "max_value": 22.3,
            "slug": "speed",
            "values": [18.5, 17.5, 17.6, 17.5, 19.1, 19.4, "..."],
        },
    ],
    "performance_graph_available": True,
    "seconds_since_pedaling_start": [1, 51, 101, 151, 201, 251, "..."],
    "segment_list": [
        {
            "icon_name": "warmup",
            "icon_slug": "warmup",
            "length": 300,
            "metrics_type": "cycling",
            "start_time_offset": 0,
        },
        {
            "icon_name": "climbing",
            "icon_slug": "climbing",
            "length": 1800,
            "metrics_type": "cycling",
            "start_time_offset": 300,
        },
        {
            "icon_name": "cooldown",
            "icon_slug": "cooldown",
            "length": 300,
            "metrics_type": "cycling",
            "start_time_offset": 2100,
        },
    ],
    "target_metrics_performance_data": {
        "target_metrics": [
            {
                "metrics": [
                    {"lower": 25.0, "name": "resistance", "upper": 35.0},
                    {"lower": 70.0, "name": "cadence", "upper": 100.0},
                ],
                "offsets": {"end": 13, "start": 1},
                "segment_type": "cycling",
            }
        ],
        "total_expected_output": {
            "expected_lower_output": 0,
            "expected_upper_output": 0,
        },
    },
}
```

The parsed structure produced by `ParseMetricsData(...)` is much smaller:

Parsed sample:

```python
{
    1: {
        "output": 72,
        "cadence": 95,
        "resistance": 30,
        "speed": 14.2,
        "heart_rate": 111,
        "segment": "Warm Up",
    },
    51: {
        "output": 87,
        "cadence": 95,
        "resistance": 32,
        "speed": 15.3,
        "heart_rate": 113,
        "segment": "Warm Up",
    },
    101: {
        "output": 86,
        "cadence": 95,
        "resistance": 32,
        "speed": 15.3,
        "heart_rate": 119,
        "segment": "Warm Up",
    },
}
```
