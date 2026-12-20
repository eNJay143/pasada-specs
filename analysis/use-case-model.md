# Use Case Model

TITLE: Development of a Web and Android-based Privacy-Preserving Crowdsourced Bus Sighting Platform using Next.js, React, TypeScript, Tailwind CSS, and Supabase for Sogod–Ormoc Metro Bus Commuters
TEAM: Astrolab

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate user: Sign up, sign in, sign out with Google, and manage privacy consent
    a. Manage consent
    b. Show sign-in error
B. Manage user accounts: Maintain accounts, user levels, and posting restrictions
    c. Assign user roles
    d. Restrict posting access
C. Browse corridor status: View live corroborated bus activity, seat availability, and stop queues
    e. View corridor map and feed
    f. Browse offline stop directory
D. Submit stop observation: Broadcast location-verified bus, seat, or queue updates online
    g. Verify stop proximity
    h. Confirm active observation
    i. Enforce submission cooldown
E. Corroborate and purge observations: Publish multi-contributor evidence and purge expired records
    j. Publish corroborated status
    k. Purge expired observations
F. Moderate flagged observations: Flag inaccurate fields and review flags using internal guideline hits
    l. Flag published field
    m. Review flag and issue hit
G. Manage pilot operations: Configure corridors, stops, geofences, sponsors, and view aggregate metrics
    n. Configure corridors and geofences
    o. View aggregate pilot metrics
H. View cooperative dashboard: Monitor live corroborated corridor demand and bus activity

## Actors
1. Guest
2. Contributor
3. Cooperative Operator
4. Moderator
5. Administrator
6. Google Authentication Service
7. Device Location Service

## Generalizations

## Communications
1 -> C
2 -> {A, C, D, F}
3 -> {A, H}
A <- 6
B <- {4, 5}
D <- 7
E <- 5
F <- {4, 5}
G <- 5

## Relationships
a <- A
b <- A
B -> c
d <- B
C -> e
f <- C
D -> {g, i}
h <- D
E -> {j, k}
F -> {l, m}
G -> n
o <- G

## Specifications
A:
- pre-condition: The user has an active Google account and an internet connection.
- post-condition: The user is signed in with recorded consent preferences or signed out cleanly.
- exception: If Google authentication fails or is cancelled, then show a sign-in error on the authentication screen.
B:
- pre-condition: The administrator is signed in with account management privileges.
- post-condition: The target user account role or posting restriction is updated.
- exception: If the target account cannot be updated or violates role rules, then show an error message on the account management panel.
C:
- pre-condition: The user opens the Web or Android application.
- post-condition: The corridor map and directional feed display current corroborated stop statuses and observation ages.
- exception: If the device is offline, then show an offline label with the cached stop directory on the corridor screen.
D:
- pre-condition: The contributor is signed in, online, and within 150 m of a configured boarding stop.
- post-condition: The observation or confirmation is accepted, raw coordinates are discarded, and the two-minute cooldown starts.
- exception: If location permission is denied, approximate, or outside 150 m, then show the rejection reason while keeping browsing available on the submission screen.
E:
- pre-condition: At least one stop observation is submitted, confirmed, removed, or reaches its expiry window.
- post-condition: The public stop summary reflects current corroborated evidence and expired or removed records are purged within five minutes.
- exception: If the scheduled purge job fails, then show an operational alert on the system administration log.
F:
- pre-condition: The contributor is signed in and views a published stop field, and the moderator is signed in to review flags.
- post-condition: The flag is resolved by dismissal, observation removal, or an internal guideline hit without public reputation scores.
- exception: If a flagged observation has already expired before review, then show an expired status notice on the moderation queue.
G:
- pre-condition: The administrator is signed in with pilot operations privileges.
- post-condition: The corridor routes, stop geofences, active vehicle types, sponsor placements, or aggregate pilot metrics are updated and displayed.
- exception: If a geofence boundary or corridor configuration is invalid, then show a validation error on the operations console.
H:
- pre-condition: The cooperative operator is signed in with an active corridor dashboard subscription.
- post-condition: The cooperative dashboard displays live corroborated bus activity, seat availability, and stop queues for assigned routes.
- exception: If the cooperative subscription is inactive or expired, then show a subscription renewal notice on the cooperative dashboard.

## Basic flow
A:
1. The user opens the sign-in screen. -> The privacy notice and Google Sign-In option load.
2. The user taps Google Sign-In and selects an account. -> Google Authentication Service verifies the account and returns a session token.
3. The user confirms or updates consent preferences. -> {"The session is created.", "The corridor feed loads."}
B:
1. The administrator opens the user management panel. -> The list of accounts and assigned user levels loads.
2. The administrator selects an account and updates its role or posting restriction. -> {"The updated role or restriction is saved.", "The confirmation notice displays."}
C:
1. The user opens the corridor screen and chooses To Ormoc or To Sogod. -> The corridor map and directional stop list load with non-intrusive sponsor placements.
2. The user selects a named pilot stop. -> The system displays bus activity, seat availability, stop queue status, and observation age separately.
D:
1. The contributor selects a pilot stop and direction and taps to submit or confirm an observation. -> The system explains foreground location use and requests one location check from Device Location Service.
2. Device Location Service returns the location check within 150 m. -> The system maps the check to the configured stop and discards raw coordinates immediately.
3. The contributor selects bus activity, optional seat availability, or stop queue and submits. -> {"The system verifies the two-minute account cooldown.", "The observation is accepted with its expiry window."}
E:
1. The system receives a new submission, confirmation, removal, or expiry event. -> The corroboration engine counts distinct unexpired accounts per stop, direction, and field.
2. Two or more distinct accounts agree on one value. -> {"The system publishes the community-confirmed value with latest observation age.", "Expired or removed records and account links are purged within five minutes."}
F:
1. The contributor selects a published stop field, chooses a flag reason, and submits. -> The system opens a moderation review entry.
2. The moderator opens the moderation queue and inspects the flagged observation. -> The system displays the observation context and reason.
3. The moderator dismisses the flag, removes the observation, or records an internal guideline hit. -> {"The moderation decision is saved.", "The public stop summary recalculates immediately."}
G:
1. The administrator opens the pilot operations console. -> The current corridors, named stops, geofences, sponsor placements, and aggregate metrics load.
2. The administrator updates a stop geofence, corridor setting, or sponsor slot and saves. -> {"The updated configuration is stored.", "Both Web and Android clients receive the updated stop list."}
H:
1. The cooperative operator opens the cooperative dashboard. -> The system verifies the active cooperative subscription.
2. The cooperative operator selects an assigned corridor and direction. -> The dashboard displays live corroborated stop queues, seat availability, and bus activity.
```
