# Outdoor Running Workout Performance Metrics

This is a representative sample of the payload returned by an outdoor run
performance endpoint. I do not currently have a synced outdoor run on this
account, so the coordinates below are synthetic but internally consistent and
match the API response shape.

Redaction rules used here:
- IDs are replaced with placeholders like `<workout_id>` and `<segment_id>`.
- Lat/lon values are rounded and represented as generic coordinates.
- Long coordinate arrays are shortened with `...`.

Sample return:

```python
{
    "average_summaries": [
        {
            "display_name": "Avg Pace",
            "display_unit": "min/mi",
            "slug": "avg_pace",
            "value": 11.11,
        },
        {
            "display_name": "Avg Speed",
            "display_unit": "mph",
            "slug": "avg_speed",
            "value": 5.4,
        },
    ],
    "duration": 1200,
    "has_apple_watch_metrics": False,
    "is_class_plan_shown": True,
    "is_location_data_accurate": True,
    "location_data": [
        {
            "segment_id": "<segment_id>",
            "coordinates": [
                {
                    "accuracy": 32.81,
                    "distance": 0.0,
                    "distance_display_unit": "mi",
                    "latitude": 42.1234,
                    "longitude": -71.1234,
                    "seconds_offset_from_start": 1,
                },
                {
                    "accuracy": 16.4,
                    "distance": 0.01,
                    "distance_display_unit": "mi",
                    "latitude": 42.1236,
                    "longitude": -71.1232,
                    "seconds_offset_from_start": 15,
                },
                {
                    "accuracy": 16.4,
                    "distance": 0.02,
                    "distance_display_unit": "mi",
                    "latitude": 42.1239,
                    "longitude": -71.1228,
                    "seconds_offset_from_start": 30,
                },
                "...",
            ],
        }
    ],
    "metrics": [
        {
            "average_value": 11.11,
            "display_name": "Pace",
            "display_unit": "min/mi",
            "max_value": 8.92,
            "slug": "pace",
            "values": [11.5, 11.4, 11.2, 11.1, 10.9, 10.8, "..."],
        },
        {
            "average_value": 5.4,
            "display_name": "Speed",
            "display_unit": "mph",
            "max_value": 6.7,
            "slug": "speed",
            "values": [5.2, 5.3, 5.4, 5.5, 5.7, 5.8, "..."],
        },
    ],
    "performance_graph_available": True,
    "seconds_since_pedaling_start": [1, 2, 3, 4, 5, 6, "..."],
    "segment_list": [
        {
            "icon_name": "outdoor_run",
            "icon_slug": "outdoor_run",
            "length": 1200,
            "metrics_type": "outdoor_run",
            "start_time_offset": 0,
        }
    ],
}
```

The parsed structure produced by `ParseMetricsData(...)` keeps only the
per-second coordinates and segment metadata.

Parsed sample:

```python
{
    1: {
        "accuracy": 32.81,
        "distance": 0.0,
        "distance_display_unit": "mi",
        "latitude": 42.1234,
        "longitude": -71.1234,
        "seconds_offset_from_start": 1,
        "segment_name": "Outdoor Run",
        "segment_metrics_type": "outdoor_run",
    },
    15: {
        "accuracy": 16.4,
        "distance": 0.01,
        "distance_display_unit": "mi",
        "latitude": 42.1236,
        "longitude": -71.1232,
        "seconds_offset_from_start": 15,
        "segment_name": "Outdoor Run",
        "segment_metrics_type": "outdoor_run",
    },
}
```
