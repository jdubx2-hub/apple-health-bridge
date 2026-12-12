# Apple Health Bridge

A small native iOS companion app for reading selected Apple Health workout data and sending normalized workout records to the personal Workout Logger.

## Purpose

This project is the Apple Health / HealthKit ingestion layer. It does not own workout history, training analytics, or JMT planning logic.

- **Workout Logger** owns the canonical workout history and manual enrichment.
- **Apple Health Bridge** reads HealthKit data and prepares minimal workout records for import.
- **Oura Analyzer** remains a separate source for activities that are not being imported from Apple Health.

## Initial prototype

The first milestone is a local HealthKit proof of concept. It should:

1. Request read access to workouts and workout routes.
2. Retrieve a small sample of historical hikes and swims.
3. Inspect workout UUID, activity type, start/end time, duration, distance, and available elevation metadata.
4. Read route locations for hikes where route data is available.
5. Calculate and validate cumulative elevation gain from route altitude samples.
6. Display diagnostic results locally; no backend sync in this milestone.

## Data principles

- Use the HealthKit workout UUID as the source record identifier.
- Keep HealthKit access read-only.
- Request only the HealthKit types needed for the prototype.
- Do not upload raw route traces or retain unnecessary health data.
- Normalize units at the integration boundary; Workout Logger stores distance and elevation in meters and duration in seconds.
- Treat route-derived elevation as optional until validated against known hikes.
- Do not assume every workout has an associated route or usable altitude samples.

## Development

Requires a Mac with Xcode and an iPhone (or a compatible iOS simulator for UI work). HealthKit permissions and real workout/route data should be tested on a physical device.

The initial app will use Swift and SwiftUI with HealthKit. Backend integration will be added only after workout and route extraction are validated.

## Planned milestones

- [ ] Create minimal SwiftUI iOS app with HealthKit capability.
- [ ] Request workout and route read permissions.
- [ ] List recent workouts and inspect metadata.
- [ ] Retrieve hiking route samples.
- [ ] Implement and test elevation-gain calculation.
- [ ] Define normalized import payload compatible with Workout Logger.
- [ ] Add authenticated sync to Workout Logger.
