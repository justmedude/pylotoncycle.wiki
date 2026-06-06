# Live API Call Examples

These examples were captured from a live authenticated client created with the
local username/password auth file. Personal identifiers are omitted; the goal
here is to show the call pattern and the shape of the returned payloads.

## Account Calls

```python
client.GetMe()
```

Returns the current user record with profile, subscription, workout, and
relationship fields.

Sample return:

```python
{
    "id": "<user_id>",
    "username": "<username>",
    "total_workouts": 1234,
    "is_onboarded": True,
    "workout_counts": {
        "cycling": 900,
        "running": 120,
        "strength": 214,
    },
}
```

```python
client.GetSettings()
```

Returns user settings such as privacy, units, language preferences, and device
flags.

Sample return:

```python
{
    "distance_unit": "mi",
    "height_unit": "in",
    "weight_unit": "lb",
    "timezone": "America/New_York",
    "privacy": "everyone",
}
```

```python
client.GetUserOverviewById()
```

Returns a summary object with:

- `workout_counts`
- `first_party_or_partner_3p_workout_counts`
- `streaks`
- `personal_records`
- `achievement_counts`

Sample return:

```python
{
    "id": "<user_id>",
    "workout_counts": {
        "cycling": 900,
        "running": 120,
        "strength": 214,
    },
    "streaks": {
        "weekly": 6,
        "monthly": 22,
    },
    "personal_records": [
        {"title": "Longest Ride", "value": "60 min"},
    ],
    "achievement_counts": {
        "cycling": 42,
        "running": 12,
    },
}
```

```python
client.GetAchievementsById()
```

Returns a payload with a top-level `categories` list.

Sample return:

```python
{
    "categories": [
        {"name": "Cycling", "count": 42},
        {"name": "Strength", "count": 18},
    ]
}
```

```python
client.GetActivityCalendarById()
```

Returns a payload with a top-level `months` list.

Sample return:

```python
{
    "months": [
        {"month": "2026-05", "workouts": 19},
        {"month": "2026-06", "workouts": 4},
    ]
}
```

```python
client.GetFollowingById()
```

Returns a paged collection. On the live account used for testing, the first
page returned:

- `count = 20`
- `total = 30`
- `page = 0`
- `page_count = 2`

Sample return:

```python
{
    "count": 20,
    "total": 30,
    "page": 0,
    "page_count": 2,
    "data": [
        {"id": "<user_id_1>", "name": "<user_name_1>"},
        {"id": "<user_id_2>", "name": "<user_name_2>"},
    ],
}
```

```python
client.GetSubscriptions()
client.GetReferralHistoryById()
```

Both return account-level objects. `GetSubscriptions()` returns subscription
groupings; `GetReferralHistoryById()` returns referral code and usage details.

Sample returns:

```python
{
    "subscriptions": [...],
    "digital_subscriptions": [...],
    "ios_subscriptions": [...],
}
```

```python
{
    "user_id": "<user_id>",
    "code": "<referral_code>",
    "usages": 3,
    "usages_remaining_this_year": 7,
}
```

## Reference and Discovery

```python
client.GetBrowseCategories(library_type="on_demand")
```

Returns a payload with a top-level `browse_categories` list.

Sample return:

```python
{
    "browse_categories": [
        {"slug": "cycling", "title": "Cycling"},
        {"slug": "strength", "title": "Strength"},
    ]
}
```

```python
client.GetInstructors()
```

Returns a paged instructor collection. On the live account used for testing,
the collection returned:

- `count = 57`
- `total = 57`
- `page_count = 1`

Sample return:

```python
{
    "count": 57,
    "total": 57,
    "page": 0,
    "page_count": 1,
    "data": [
        {"id": "<instructor_id>", "name": "<instructor_name>"},
    ],
}
```

```python
client.GetRideMetadataMappings()
```

Returns a mapping object with keys such as:

- `class_types`
- `content_focus_labels`
- `content_formats`
- `difficulty_levels`
- `fitness_disciplines`
- `instructors`

Sample return:

```python
{
    "fitness_disciplines": [...],
    "instructors": [...],
    "class_types": [...],
}
```

```python
client.GetArchivedRides(limit=1)
client.GetLiveRides(limit=1)
```

Both return paged ride collections. The archived feed included the familiar
`data`, `count`, `total`, `page`, `page_count`, and filter metadata fields.
The live feed returned a similar collection with `rides`/`data`-style metadata.

Sample archived return:

```python
{
    "count": 1,
    "total": 47193,
    "page": 0,
    "page_count": 47193,
    "data": [
        {"id": "<ride_id>", "title": "<ride_title>", "instructor": {"name": "<instructor_name>"}},
    ],
}
```

Sample live return:

```python
{
    "count": 1,
    "total": 170,
    "limit": 1,
    "rides": [
        {"id": "<ride_id>", "title": "<ride_title>", "instructor": {"name": "<instructor_name>"}},
    ],
}
```

```python
client.GetRideDetailsById(ride_id)
```

Returns a rich ride detail container with:

- `ride`
- `playlist`
- `segments`
- `target_metrics_data`
- `target_class_metrics`
- `averages`
- `related_rides`

Sample return:

```python
{
    "ride": {
        "id": "<ride_id>",
        "title": "<ride_title>",
        "instructor": {"name": "<instructor_name>"},
    },
    "playlist": [...],
    "segments": [...],
    "averages": {...},
    "target_metrics_data": {...},
}
```

```python
client.GetRecentFollowingWorkoutsByRideId(ride_id, limit=1)
```

Returns a paged collection. On the sample ride I tested, the collection was
empty:

- `count = 0`
- `total = 0`
- `page_count = 0`

Sample return:

```python
{
    "count": 0,
    "total": 0,
    "page": 0,
    "page_count": 0,
    "data": [],
}
```

```python
client.GetRideFilters(library_type="on_demand")
```

Under the tested parameters, this returned the API error payload shape rather
than a collection:

- `status`
- `error_code`
- `message`
- `details`
- `subcode`

Sample return:

```python
{
    "status": 400,
    "error_code": 101,
    "message": "Invalid request",
    "details": "Missing or unsupported filter parameters",
    "subcode": 0,
}
```

That is useful to keep in mind if we decide to document or wrap this endpoint
more explicitly.

## Workout Calls

```python
workout_list = client.GetWorkoutList(1)
workout_id = workout_list[0]["id"]
workout_detail = client.GetWorkoutById(workout_id)
metrics = client.GetWorkoutMetricsById(workout_id)
parsed = client.ParseMetricsData(metrics)
```

The workout detail payload includes the workout record plus a nested `ride`
object. The metrics payload includes:

- `average_summaries`
- `metrics`
- `seconds_since_pedaling_start`
- `segment_list`
- `location_data`
- `target_metrics_performance_data`

Sample return:

```python
{
    "duration": 2700,
    "metrics": [
        {"slug": "cadence", "values": [98, 99, 101, "..."]},
        {"slug": "output", "values": [138, 120, 122, "..."]},
    ],
    "seconds_since_pedaling_start": [1, 51, 101, "..."],
    "segment_list": [
        {"name": "Warm Up", "start_time_offset": 0, "length": 300},
    ],
    "location_data": [],
}
```

`ParseMetricsData(...)` converts that into a second-indexed dictionary. On the
sample workout used for this page, the parsed result had 25 entries.

Sample parsed output:

```python
{
    1: {"cadence": 98, "output": 138, "segment": "Warm Up"},
    51: {"cadence": 84, "output": 165, "segment": "Main Set"},
    101: {"cadence": 85, "output": 92, "segment": "Cool Down"},
}
```

Important call note: `GetWorkoutSummaryById()` and `GetWorkoutMetricsById()`
expect a workout ID, not a ride ID. Calling them with a ride ID returns the
standard API error payload instead of workout data.

## User Search

```python
client.SearchUsers(client.username, limit=1)
client.GetUserByIdOrUsername(client.username, is_onboarded="true")
```

`SearchUsers(...)` returns a paged search collection. For the live test query,
the response returned `count = 1` and `total = 7`.

Sample return:

```python
{
    "count": 1,
    "total": 7,
    "page": 0,
    "page_count": 7,
    "data": [
        {"id": "<user_id>", "username": "<username>", "name": "<display_name>"},
    ],
}
```

`GetUserByIdOrUsername(...)` returns a full user record when called with a
username or user ID.

Sample return:

```python
{
    "id": "<user_id>",
    "username": "<username>",
    "name": "<display_name>",
    "is_onboarded": True,
}
```

## Challenges

```python
client.GetCurrentChallenges(True)
client.GetUpcomingChallenges(False)
```

Both return a challenge container with:

- `challenges`
- `next`
- `previous`
- `user`

Sample return:

```python
{
    "challenges": [],
    "next": None,
    "previous": None,
    "user": {"id": "<user_id>"},
}
```

On the live account used for testing, the challenge list was empty.
