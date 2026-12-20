# Business Requirements

TITLE: Development of a Web and Android-based Privacy-Preserving Crowdsourced Bus Sighting Platform using Next.js, React, TypeScript, Tailwind CSS, and Supabase for Sogod–Ormoc Metro Bus Commuters
TEAM: Astrolab

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google Sign-In and manage their privacy consent preferences.
2. Administrators will be able to manage user accounts, assign user levels, and revoke posting privileges.
3. The users can browse live corroborated bus activity, seat availability, and stop queue conditions by stop and destination without signing in or sharing location.
3.1. The users can view a corridor map and directional feed for To Ormoc and To Sogod that show observation age and non-intrusive corridor sponsor placements.
3.2. The users can view a cached corridor and stop directory offline with an offline label and last refresh time while hiding live values until reconnected.
4. The users can submit and corroborate location-verified, time-limited observations of bus activity, seat availability, and stop queues while online.
4.1. The app will verify contributor proximity within 150 m of a configured boarding stop through a single foreground location check and discard raw coordinates immediately.
4.2. The users can confirm an active observation at the same stop while the app enforces one submission per account every two minutes across Web and Android.
5. The app will automatically corroborate, expire, and purge transient observations so only multi-contributor evidence is published.
5.1. The app will publish a stop field only when at least two distinct accounts agree, indicate when reports disagree, and withdraw expired observations automatically.
5.2. The app will purge expired or removed observations and their account links within five minutes and exclude transient reports from retained backups.
6. The users can flag inaccurate or abusive published observations and moderators can review flags using internal guideline hits.
6.1. Moderators will be able to dismiss flags, remove inaccurate observations, or record internal guideline hits and restrict posting without public reputation scores.
7. Administrators will be able to configure corridors, named stops, boarding geofences, directions, active vehicle types, sponsor placements, and view aggregate pilot metrics.
8. Subscribed transport cooperatives will be able to view a corridor visibility dashboard summarizing live corroborated bus activity and stop demand.
---
-1. The platform will maintain a consistent, low-bandwidth, mobile-first interface across Web and Android free of deceptive design patterns.
-2. The platform will comply with the Philippine Data Privacy Act (RA 10173) and National Privacy Commission security, consent, and breach-management standards.
-3. The app will provide anonymized, aggregated corridor analytics and API feeds for local government route planning after a separate privacy review and a minimum of three distinct contributors per retained measure.
-4. The app will expand beyond Metro Bus on the Sogod–Ormoc corridor to additional public utility vehicle types and regional corridors once pilot criteria are met.
-5. The app will provide machine learning arrival-window and stop-queue predictions trained strictly on de-identified aggregate buckets.
-6. The app will support push notifications, fare information, and in-app multilingual help guides.
-7. The system will run automated backup and recovery verification drills ensuring restored services never republish expired observations or individual travel trails.

## Functional Requirements
1. Google Authentication: The system shall allow the users to sign up, sign in, and sign out securely using Google Sign-In across Web and Android.
1. Consent Management: The system shall allow the users to review privacy notices and grant or withdraw consent electronically as easily as granting it.
2. Account and Role Management: The system shall allow the users to add, edit, deactivate, and assign role levels to accounts when authorized as administrators.
2. Posting Restrictions: The system shall allow the users to suspend or restore contributor posting access when authorized as administrators or moderators.
3. Guest Corridor Browsing: The system shall allow the users to browse live corroborated bus activity, seat availability, and stop queues by stop and destination without signing in or granting location access.
3.1. Corridor Map and Directional Feed: The system shall allow the users to switch between To Ormoc and To Sogod views on the corridor map and directional feed, showing separate field statuses, observation ages, and non-intrusive corridor sponsor placements.
3.2. Offline Stop Directory: The system shall allow the users to view the cached corridor and stop directory while offline with an offline indicator and last refresh timestamp, hiding stale live values and discarding unsent drafts.
4. Observation Submission: The system shall allow the users to submit online observations for bus activity, optional seat availability, and stop queues tied to a selected pilot stop and direction.
4.1. Foreground Geofence Verification: The system shall allow the users to complete a single foreground location check verifying proximity within 150 m of a boarding stop, handle approximate or denied location gracefully, require explicit stop selection on overlapping zones, and discard raw coordinates immediately.
4.2. Observation Confirmation and Cooldown: The system shall allow the users to confirm an active stop observation with its own expiry window while enforcing a shared two-minute submission cooldown per account across Web and Android.
5. Corroboration Engine: The system shall allow the users to view only corroborated stop evidence recalculated automatically on every submission, confirmation, removal, and expiry.
5.1. Distinct-Account Publication Rules: The system shall allow the users to see community-confirmed values when at least two distinct accounts agree, reports disagree when multiple values qualify, and no recent confirmed report when fewer than two distinct accounts support a value.
5.2. Automated Expiry and Purge: The system shall allow the users to rely on immediate hiding of expired observations (15 minutes for bus activity and seats, 20 minutes for queues) and automated purging of expired or removed records and account links within five minutes.
6. Observation Flagging: The system shall allow the users to flag a published stop field with a structured reason such as wrong direction or suspected abuse.
6.1. Moderation Queue and Guideline Hits: The system shall allow the users to review flagged observations, dismiss flags, remove inaccurate evidence, and issue or revoke internal guideline hits without displaying public reputation scores when authorized as moderators.
7. Corridor and Geofence Administration: The system shall allow the users to create and update routes, named stops, boarding geofences, directions, active PUV types, and corridor sponsor slots when authorized as administrators.
7. Aggregate Pilot Analytics: The system shall allow the users to view de-identified aggregate coverage and usefulness metrics without individual identities or travel trails when authorized as administrators.
8. Cooperative Visibility Dashboard: The system shall allow the users to view a subscribed operator corridor dashboard displaying live corroborated stop queues, seat availability, and bus activity along assigned routes.
```
