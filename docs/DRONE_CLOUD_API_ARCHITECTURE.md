# Mataki Drone & DJI Cloud API Foundation

Status: architecture proposal; no production database changes or DJI credentials configured.

## Objective

Extend the existing Mataki CRM in place so it can receive, store, relate and display data from DJI Pilot 2 / DJI Cloud API. Preserve the current Supabase authentication, organisation tenancy, roles, building records, multiple-business-per-building relationships, prospecting map and existing workflows.

The first delivery is an integration-ready foundation, not direct aircraft control from the CRM.

## Existing application baseline

- Repository: MatakiTim/Mataki-prospecting
- Current frontend: single-page HTML application in `index.html`, Leaflet map and Supabase JS client.
- Authentication: Supabase Auth.
- Tenant context: `organization_memberships`, `organization_id`.
- Existing domain tables referenced by the application include `buildings`, `building_clients`, `businesses` and associated contact/record relationships.
- Existing application includes role-aware UI, Supabase Realtime, cloud record loading and staff/team management.

Do not replace or duplicate these existing records. The drone and inspection domain must extend them.

## DJI integration facts

DJI Cloud API is a server integration. The aircraft does not connect directly to the Mataki browser application. In a Pilot 2 workflow, DJI Pilot 2 on the remote controller acts as the gateway between the aircraft and Mataki's cloud services.

DJI Cloud API uses MQTT, HTTPS and WebSocket. The Mataki backend will need:
- An MQTT broker / compatible MQTT service for device telemetry and event messages.
- HTTPS API endpoints for DJI service callbacks and integration operations.
- WebSocket support for applicable live communication.
- Object storage for media uploads, using temporary upload credentials where required.
- A secure backend service to authenticate, validate, route and persist incoming data.

DJI documents media upload from Pilot 2 to a third-party server and supports S3-compatible object storage. The Mataki browser should receive authorised media references or short-lived signed URLs, not permanent storage credentials.

DJI's published Cloud API compatibility information lists the Matrice 4E as supported through DJI Pilot 2. Confirm the required Cloud API version, firmware, controller, regional availability and payload compatibility with DJI/dealer before procurement.

Official references:
- https://developer.dji.com/cloud-api/
- https://developer.dji.com/doc/cloud-api-tutorial/en/overview/product-architecture.html
- https://developer.dji.com/doc/cloud-api-tutorial/en/feature-set/pilot-feature-set/pilot-media-management.html
- https://developer.dji.com/doc/cloud-api-tutorial/en/overview/basic-concept/websocket.html
- https://enterprise.dji.com/matrice-4-series/faq

## Proposed system architecture

1. DJI aircraft + remote controller running DJI Pilot 2.
2. DJI Cloud API connection from Pilot 2 to Mataki's backend integration services.
3. Mataki integration service:
   - validates device/workspace identity and message authenticity;
   - records the original event payload and processing status;
   - normalises DJI data into Mataki domain records;
   - handles retries and duplicate delivery safely;
   - issues temporary object-storage upload credentials or signed download URLs;
   - never exposes DJI secrets, MQTT credentials or service-role keys to the browser.
4. Supabase Postgres stores tenant-scoped operational metadata and relationships.
5. Private object storage stores original photographs, video, flight logs, point clouds and derived models.
6. Existing Mataki CRM displays aircraft, missions, flights, media, inspections and findings in the relevant customer/building context.

Keep the DJI adapter separate from the CRM domain model. This allows Mataki to support other drone manufacturers or manually uploaded data later.

## Proposed data model

These are proposed entities only. Do not create migrations until the current live Supabase schema, foreign keys, RLS policies and role permissions have been inspected and reconciled.

### DJI and flight operations

- `drone_aircraft`: organisation_id, provider, provider_device_id, aircraft_model, serial_number (restricted), display_name, status, last_seen_at.
- `drone_controllers`: organisation_id, provider, provider_device_id, controller_model, display_name, status, last_seen_at.
- `drone_missions`: organisation_id, building_id, mission_name, mission_type, planned_at, status, created_by, provider_mission_id, metadata.
- `drone_flights`: organisation_id, building_id, mission_id, aircraft_id, controller_id, provider_flight_id, started_at, ended_at, status, flight_summary.
- `drone_telemetry`: organisation_id, flight_id, recorded_at, latitude, longitude, altitude, relative_altitude, heading, speed, positioning_source, rtk_solution, accuracy_metadata, raw_event_id. Consider time-series partitioning/retention before high-frequency telemetry is enabled.
- `dji_event_log`: organisation_id (nullable until tenant mapping is resolved), provider, event_id, event_type, provider_device_id, received_at, payload_json, processing_status, processed_at, error_message. Enforce idempotency using a stable provider event identifier where available.

### Media and inspection

- `drone_media`: organisation_id, building_id, flight_id, mission_id, provider_media_id, storage_bucket, storage_key, media_type, captured_at, latitude, longitude, altitude, camera_metadata, checksum, upload_status, processing_status.
- `inspections`: organisation_id, building_id, customer/business relationship as appropriate, inspection_type, status, started_at, completed_at, inspector_id, source.
- `inspection_assets`: organisation_id, building_id, parent_asset_id, asset_type, asset_code, bay_identifier, position/geometry reference, attributes. Model rack, row, bay, frame, upright and beam relationships without assuming a single company owns an entire building.
- `inspection_findings`: organisation_id, inspection_id, asset_id, media_id, finding_type, severity, description, detection_source (AI/manual), confidence, review_status, reviewed_by, reviewed_at.
- `inspection_measurements`: organisation_id, inspection_id, asset_id, finding_id, measurement_type, value, unit, method, uncertainty, coordinate_reference, source_media_id, reviewer_id.

Use UUID primary keys and explicit foreign keys. Preserve provider IDs separately from Mataki IDs. Store units, coordinate reference system, measurement method and uncertainty for all dimensional/position measurements. Do not treat AI output as a confirmed structural assessment until reviewed by an appropriately qualified inspector.

## Tenant security and data governance

- Every tenant-owned row carries `organization_id`.
- Enable and test Supabase Row Level Security on every new tenant-owned table.
- Policies must derive tenant access from the authenticated user's existing organisation membership, not from a client-supplied organisation ID alone.
- Use least-privilege roles for viewing media, managing missions, reviewing findings and administering integrations.
- Keep raw event payloads and serial numbers access-controlled.
- Store media in private buckets; use short-lived signed URLs.
- Keep DJI credentials, MQTT secrets, object-storage credentials and Supabase service-role keys exclusively in backend secrets.
- Audit who viewed, edited, approved or exported inspection findings and reports.
- Define media retention, customer access, export and deletion policies before production use.

## CRM user experience proposal

Add a Drone & Inspections area to the existing application navigation. Initial sections:

1. Overview: connection state, registered aircraft, recent flights, missions needing attention.
2. Aircraft: registered aircraft/controllers, model, provider status and last seen.
3. Missions: building-linked inspection missions and their flight history.
4. Flight detail: timeline, telemetry summary, RTK status, media and upload/processing state.
5. Inspection workspace: media review, asset association, findings, measurements and human approval.
6. 3D / point-cloud viewer: later phase, once a supported viewer and processing pipeline are selected.

The existing building/customer context should be the entry point. A flight should be assignable to a building and then to an inspection. A flight must not automatically be treated as an inspection report.

## Delivery phases

### Phase 0 — Discovery and schema audit
- Inspect the live Supabase schema, migrations, foreign keys, RLS policies, storage buckets and current role definitions.
- Confirm current hosting/deployment process and whether a backend/serverless runtime already exists.
- Confirm the exact DJI Cloud API version, supported workflow and required DJI developer account/credentials.
- Agree on media volume, retention, data residency and cost limits.

### Phase 1 — CRM foundation (no live DJI connection)
- Add a Drone & Inspections navigation area and empty-state dashboard.
- Add tenant-scoped database migrations only after schema/RLS review.
- Add aircraft, mission, flight and media metadata views using test fixtures.
- Add backend ingestion interfaces and event audit/idempotency model.
- Add private media storage and signed URL flow.

### Phase 2 — DJI sandbox / test integration
- Configure DJI Pilot 2 to connect to a non-production Mataki environment.
- Receive device topology/status, telemetry and media metadata.
- Test media upload to private object storage.
- Verify retries, duplicate events, out-of-order messages, disconnections and tenant isolation.

### Phase 3 — Inspection workflow
- Link flights/media to a building and inspection.
- Introduce rack assets, findings, measurements and human review.
- Add AI processing as a separate asynchronous job pipeline.

### Phase 4 — 3D and advanced automation
- Process and display point clouds / 3D models.
- Associate model geometry with rack assets and bay identifiers.
- Add repeat-inspection comparison and trend reporting.

## Acceptance criteria for the first integration-ready release

- Existing prospecting, customer, multi-company building, team and permission workflows continue to work unchanged.
- A staff member can open a Drone & Inspections area without DJI hardware connected.
- Test aircraft, mission, flight and media records are visible only to the correct organisation.
- The backend can accept a signed/test DJI event, persist it once, and safely process a retry without duplicate records.
- A media upload can be stored privately and viewed through an expiring authorised URL.
- No DJI or privileged Supabase credentials are present in frontend code or committed files.
- Every new database table has tested RLS policies before production data is written.

## Explicit non-goals for the first release

- Do not replace DJI Pilot 2 or implement direct flight control from the CRM.
- Do not assume RTK works inside warehouses; indoor positioning is a separate capability.
- Do not claim LiDAR is built into the Matrice 4E. Payload and point-cloud workflow must be validated separately.
- Do not automatically classify an AI-detected issue as a confirmed non-compliance.
- Do not run schema changes against the live database before backup, schema review and explicit deployment approval.
