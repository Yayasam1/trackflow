# 5. Product Requirements Document (PRD)

## 5.1 Product Vision

TrackFlow is a unified parcel tracking platform designed for consumers
in Germany.

Users should be able to track parcels from different German and
international shipping carriers through one simple application.

Instead of visiting separate carrier websites, users enter a tracking
number and TrackFlow automatically identifies the carrier, retrieves
shipment events, displays the latest known location, and provides an
estimated delivery window whenever reliable data is available.

The long-term vision is to provide real-time delivery vehicle visibility
whenever an authorized and reliable GPS data source is available.

**Core promise:** One app. All your parcels. One clear delivery
overview.

## 5.2 Problem Statement

Consumers in Germany frequently receive parcels through DHL, Hermes,
DPD, GLS, UPS, and other carriers.

The tracking experience is fragmented: - Different tracking websites and
applications. - Different status messages and terminology. - Limited
visibility between sorting centres. - Inconsistent estimated delivery
information. - Limited access to live vehicle tracking. - No single
dashboard for all incoming parcels.

TrackFlow aims to solve this fragmentation.

## 5.3 Target Audience

Primary users: - Individuals living in Germany. - Frequent online
shoppers. - Amazon and e-commerce customers. - People receiving parcels
from multiple carriers. - Families managing several incoming shipments.

Initial geographic market: Germany only.

Primary interface language: German.

Additional languages: English and Arabic.

## 5.4 MVP Scope

### P0 --- Mandatory Launch Features

1.  Add a shipment using a tracking number.
2.  Automatic carrier detection where supported.
3.  Manual carrier selection when detection fails.
4.  Support major German carriers, subject to aggregator coverage:
    -   DHL
    -   Hermes
    -   DPD
    -   GLS
    -   UPS
5.  Display normalized shipment status.
6.  Display shipment event timeline.
7.  Display latest known city or logistics checkpoint when available.
8.  Display event timestamps in German local time.
9.  Display estimated delivery information only when supported by
    reliable source data.
10. Track multiple shipments in one dashboard.
11. Delete shipments.
12. Responsive mobile-first PWA.
13. Optional account creation.
14. Basic error handling and loading states.

### P1 --- Important Features

-   Interactive map showing verified shipment checkpoint coordinates.
-   Push notifications for important shipment events.
-   Shipment search and filtering.
-   Dark mode.
-   Shareable shipment status.
-   Improved estimated delivery calculations.
-   Installable PWA experience.

### P2 --- Future Features

-   Authorized live vehicle GPS.
-   Automatic shipment discovery from email (only after separate privacy
    and permission design).
-   Direct carrier API integrations.
-   Family accounts.
-   Premium subscription.
-   Advanced delivery predictions.

## 5.5 User Journey

### First-time User

1.  Opens TrackFlow.
2.  Sees a short explanation of the product.
3.  Enters a tracking number.
4.  System attempts automatic carrier identification.
5.  User confirms the carrier if necessary.
6.  Backend registers the shipment with the tracking provider.
7.  Shipment information is retrieved.
8.  User sees the shipment details and tracking timeline.

No mandatory account registration.

### Returning User

1.  Opens TrackFlow.
2.  Sees saved shipments.
3.  Opens any shipment.
4.  Views status, checkpoints and delivery estimate.
5.  Receives updates when shipment status changes, if notifications are
    enabled.

Anonymous users should retain their saved shipments on the same device,
subject to browser storage availability. The implementation must provide
a secure ownership mechanism and must not expose shipments merely
because someone knows a tracking number.

## 5.6 Main Application Screens

### Screen 1: Home Dashboard

-   TrackFlow branding.
-   Add shipment input.
-   Shipment cards.
-   Current status.
-   Carrier logo/name.
-   Estimated delivery date.
-   Last update timestamp.

### Screen 2: Add Shipment

-   Tracking number input.
-   Automatic carrier detection.
-   Carrier selection fallback.
-   Optional destination postal code when required by the provider.
-   Validation and error messages.

### Screen 3: Shipment Details

-   Carrier name.
-   Tracking number.
-   Current status.
-   Estimated delivery.
-   Last known city.
-   Last update time.
-   Chronological tracking timeline.
-   Map when useful coordinates are available.
-   External official carrier tracking link.

### Screen 4: Map

-   Verified checkpoint markers.
-   Event timestamps.
-   Clear distinction between checkpoint and vehicle location.
-   No fabricated vehicle movement or routes.

### Screen 5: Settings

-   Language selection.
-   Theme.
-   Notification preferences.
-   Privacy information.
-   Account management.
-   Delete all personal shipment data.

## 5.7 Functional Requirements

### Shipment Registration

-   Validate tracking number input.
-   Detect carrier through the selected aggregator.
-   Support manual carrier selection.
-   Prevent duplicate shipments for the same user/device.
-   Handle unsupported carriers gracefully.
-   Store provider identifiers separately from user-facing tracking
    numbers.

### Tracking Updates

-   Receive webhook events from the aggregator where supported.
-   Verify webhook authenticity.
-   Deduplicate repeated events.
-   Store event timestamps and raw provider messages.
-   Normalize statuses into a common internal format.
-   Update the dashboard automatically.

### Normalized Shipment Statuses

-   Information Received
-   In Transit
-   Out for Delivery
-   Available for Pickup
-   Delivered
-   Delivery Attempt Failed
-   Exception
-   Expired
-   Unknown

### Estimated Delivery

Priority order: 1. Carrier-provided delivery estimate. 2.
Aggregator-provided estimated delivery date. 3. Internal estimate based
on available shipment events.

Internal estimates must be labelled as estimates and must not imply GPS
accuracy. If the source does not support a reliable estimate, show that
no reliable estimate is currently available.

## 5.8 GPS Transparency Requirement

TrackFlow must never present an estimated location as a real GPS
location.

The application must distinguish between:

**LIVE GPS**\
Actual vehicle coordinates received from an authorized GPS source.

**LAST KNOWN CHECKPOINT**\
The last verified logistics scan or checkpoint reported by the carrier
or tracking provider.

**ESTIMATED LOCATION**\
An approximate location inferred from available historical events or
routing data.

If vehicle GPS is unavailable, the application must clearly communicate
that live tracking is unavailable.

Checkpoint coordinates must never be represented as the current location
of a delivery vehicle.

## 5.9 Technical Architecture --- Proposed, Not Yet Implemented

### Frontend

-   Next.js
-   TypeScript
-   Tailwind CSS
-   Responsive PWA
-   Service Worker
-   Web App Manifest

### Backend

-   Supabase
-   PostgreSQL
-   Supabase Edge Functions or secure server-side API routes
-   Webhook processing

### Tracking Provider

Initial evaluation: - 17TRACK API - AfterShip Tracking API

Use a provider abstraction layer so the tracking provider can be
replaced without rewriting the application.

### Maps

-   OpenStreetMap-compatible map provider.
-   Leaflet or MapLibre.
-   Display only coordinates supplied by verified data sources.

### Hosting

-   Vercel for frontend.
-   Supabase for database and backend services.

### Notifications

-   Web Push Notifications.
-   Firebase Cloud Messaging or compatible push infrastructure.

## 5.10 Database Requirements --- Initial Proposal

### Shipments

-   id
-   anonymous_user_id or user_id
-   tracking_number
-   carrier_code
-   provider_tracking_id
-   current_status
-   estimated_delivery
-   latest_checkpoint
-   created_at
-   updated_at

### Tracking Events

-   id
-   shipment_id
-   provider_event_id
-   status
-   raw_status
-   description
-   city
-   postal_code
-   latitude
-   longitude
-   event_timestamp
-   source_type

### Users

-   id
-   email
-   preferred_language
-   created_at

### Device Sessions

-   id
-   anonymous_user_id
-   secure_session_token_hash
-   created_at

All user-owned records must be protected by appropriate database access
policies. This schema is an initial proposal and should be reviewed
before migrations are written.

## 5.11 Security and Privacy

-   Never expose API keys in frontend code.
-   Store provider credentials in server-side environment variables.
-   Validate and authenticate incoming webhooks.
-   Apply request rate limits.
-   Prevent tracking-number enumeration.
-   Use HTTPS.
-   Implement secure access to anonymous user shipments.
-   Allow users to delete their shipments and associated data.
-   Minimize collection of personal information.
-   Provide German privacy information and a GDPR-compliant privacy
    policy.
-   Define data retention and deletion procedures.

Email integration is excluded from the MVP.

## 5.12 Non-Functional Requirements

-   Mobile-first interface.
-   Fast loading.
-   Accessible design.
-   Clear error messages.
-   Reliable database operations.
-   Responsive layout on iPhone and Android.
-   German date/time formatting.
-   Europe/Berlin timezone.
-   Basic analytics without unnecessary personal tracking.
-   Automated tests for critical backend operations.

## 5.13 Business Model

Launch period: Free public beta.

Initial objective: User acquisition, product validation and retention.

No paid subscriptions during the initial validation period.

Future monetization: - Optional premium subscription. - Advanced
shipment notifications. - Multiple-user/family features. - Additional
delivery insights.

B2B services and enterprise integrations are outside the initial product
scope.

## 5.14 Success Metrics --- Initial Targets

-   100--500 beta users.
-   At least four major carrier integrations tested.
-   At least 95% successful registration for valid supported test
    shipments.
-   Reliable event deduplication.
-   Clear and accurate shipment status presentation.
-   Measurable repeat usage.
-   No critical security issues.

These are product targets, not guaranteed outcomes.

## 5.15 Explicitly Out of Scope

-   Building a delivery driver application.
-   Operating a GPS tracking fleet.
-   Freight, sea or air cargo tracking.
-   Fleet management.
-   Carrier dispatch management.
-   Direct partnerships with major carriers as a launch prerequisite.
-   Guaranteed live GPS for every shipment.
-   Paid subscriptions during the beta period.

## 5.16 Definition of Done

The MVP is considered ready when: 1. A user can add a valid supported
tracking number. 2. The system can identify or manually select the
carrier. 3. The shipment is registered with the tracking provider. 4.
Tracking events are received and stored. 5. The dashboard displays
accurate normalized statuses. 6. The timeline displays the correct event
history. 7. Verified location data is displayed correctly. 8.
Unsupported GPS availability is clearly communicated. 9. Anonymous users
can save and delete shipments. 10. The PWA works on mobile devices. 11.
Critical security and privacy checks pass. 12. Real test shipments from
multiple carriers have been validated.

**Product principle: Accuracy and trust are more important than
displaying a map for every shipment.**
