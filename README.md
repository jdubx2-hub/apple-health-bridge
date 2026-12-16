# Apple Health Bridge

A lightweight integration specification and test-fixture project for importing Apple Health workout summaries through **Health Auto Export**.

This repository no longer contains a native iOS / HealthKit app. Health Auto Export handles reading Apple Health and delivering workout JSON to the Workout Logger API.

## Architecture

- **Health Auto Export (iPhone):** reads Apple Health workouts and sends JSON over HTTPS.
- **Workout Logger:** owns the canonical workout history, import endpoint, database, and user-entered enrichment.
- **Oura Analyzer:** remains the separate ingestion path for daily walks, strength training, snowboarding, and other Oura-sourced activities.
- **JMT Planner:** consumes workout history from Workout Logger.

There is no second database, backend, or native companion app in this design.

## Import contract

Configure Health Auto Export to send its JSON v2 workout export to:

```text
POST https://<your-workout-logger-host>/api/v1/import/apple-health/workouts
Content-Type: application/json
X-Health-Auto-Export-Token: <shared-secret>
```

The shared secret must match the `HEALTH_AUTO_EXPORT_TOKEN` environment variable on the Workout Logger server. The endpoint is disabled when that variable is not configured and rejects requests with a missing or incorrect token.

The expected body is the Health Auto Export JSON object containing `data.workouts`.

## Fields retained

Only these summary fields are normalized and stored:

| Health Auto Export field | Workout Logger field |
|---|---|
| `id` | `source_record_id` |
| `activities[0].activityType` (fallback: `name`) | `activity_type` |
| `start` | `started_at`, `local_date` |
| `metadata.HKTimeZone` | `timezone` |
| `duration` | `duration_seconds` |
| `distance.qty` + `distance.units` | `distance_m` |
| `elevationUp.qty` + `elevationUp.units` | `elevation_gain_m` |

The import source is recorded as `apple_health`. Distance and elevation are converted to meters; duration is rounded to whole seconds.

## Filtering and privacy

- Records whose source is Oura (`source.name = Oura` or identifier `com.ouraring.oura`) are skipped. Those workouts should arrive through Oura Analyzer instead.
- The importer does not read or persist GPX/route coordinates, heart rate, calories, steps, or other ancillary health measurements.
- Maximum elevation is not part of the import contract.
- Imports are idempotent using the HealthKit workout UUID and preserve user-entered pack weight, RPE, notes, and physical-response data.
- Unknown measurements remain null; they are not converted to zero.
- Do not commit real exports, personal health data, credentials, or tokens to this repository.

## Responsibilities of this repository

- Document the Health Auto Export configuration.
- Keep synthetic, non-personal JSON fixtures for importer tests if needed.
- Record mapping decisions and edge cases discovered from real exports.
- Coordinate changes to the import contract with Workout Logger.

The production importer and its automated tests live in [Workout Logger](https://github.com/jdubx2-hub/workout-logger).
