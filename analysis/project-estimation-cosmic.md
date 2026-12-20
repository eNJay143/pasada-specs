# Project Estimation (COSMIC)

TITLE: Development of a Web and Android-based Privacy-Preserving Crowdsourced Bus Sighting Platform using Next.js, React, TypeScript, Tailwind CSS, and Supabase for Sogod–Ormoc Metro Bus Commuters
TEAM: Astrolab

## Estimate

```
# Project Estimation (Target)
Pasada

## Data List
Data Group
User Accounts and Roles
Corridors and Boarding Stops
Pilot Settings
Stop Observations
Moderation Flags and Guideline Hits
Corridor Sponsor Placements
Cooperative Subscriptions
Aggregate Pilot Tallies
Google Identity Profile
Device Foreground Location Fix

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate user,Sign in with Google,Back-end,User submits Google sign-in token,Contributor
Authenticate user,Sign out session,Back-end,User requests sign-out,Contributor
Authenticate user: Manage consent,Update privacy consent,Back-end,User grants or withdraws electronic consent,Contributor
Authenticate user: Show sign-in error,Display sign-in failure,Front-end (Web),Authentication service returns sign-in failure,Contributor
Manage user accounts,Update user account,Back-end,Administrator submits account update,Administrator
Manage user accounts: Assign user roles,Assign account role level,Back-end,Administrator assigns role level,Administrator
Manage user accounts: Restrict posting access,Set posting restriction,Back-end,Moderator or administrator restricts posting access,Moderator
Browse corridor status,Load corroborated stop status,Back-end,Guest selects stop and direction,Guest
Browse corridor status: View corridor map and feed,Load directional corridor feed,Front-end (Web),Guest selects To Ormoc or To Sogod view,Guest
Browse corridor status: Browse offline stop directory,Load cached stop directory,Front-end (Android),User opens app while offline,Guest
Submit stop observation,Record stop observation,Back-end,Contributor submits bus seat or queue observation,Contributor
Submit stop observation: Verify stop proximity,Check foreground stop geofence,Back-end,Contributor requests foreground location check,Contributor
Submit stop observation: Confirm active observation,Record observation confirmation,Back-end,Contributor confirms published stop field,Contributor
Submit stop observation: Enforce submission cooldown,Check account submission cooldown,Back-end,Contributor initiates observation or confirmation,Contributor
Corroborate and purge observations,Recalculate stop corroboration,Back-end,Observation is submitted confirmed removed or expired,Administrator
Corroborate and purge observations: Publish corroborated status,Return corroborated field status,Back-end,Client requests live stop summary,Guest
Corroborate and purge observations: Purge expired observations,Purge expired transient records,Back-end,Minutely scheduled purge runs,Administrator
Moderate flagged observations,Load moderation queue,Back-end,Moderator opens flagged observations queue,Moderator
Moderate flagged observations: Flag published field,Submit observation flag,Back-end,Contributor submits flag with reason,Contributor
Moderate flagged observations: Review flag and issue hit,Resolve flag and record hit,Back-end,Moderator submits flag decision,Moderator
Manage pilot operations,Update pilot settings,Back-end,Administrator updates pilot configuration,Administrator
Manage pilot operations: Configure corridors and geofences,Save corridor and stop geofence,Back-end,Administrator saves route stop or sponsor change,Administrator
Manage pilot operations: View aggregate pilot metrics,Load aggregate pilot metrics,Back-end,Administrator requests directional pilot tallies,Administrator
View cooperative dashboard,Load cooperative corridor dashboard,Back-end,Cooperative operator opens assigned route dashboard,Cooperative Operator

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate user,Sign in with Google,Entry,Google Identity Profile
Authenticate user,Sign in with Google,Read,User Accounts and Roles
Authenticate user,Sign in with Google,Write,User Accounts and Roles
Authenticate user,Sign in with Google,Exit,User Accounts and Roles
Authenticate user,Sign out session,Entry,User Accounts and Roles
Authenticate user,Sign out session,Write,User Accounts and Roles
Authenticate user,Sign out session,Exit,User Accounts and Roles
Authenticate user: Manage consent,Update privacy consent,Entry,User Accounts and Roles
Authenticate user: Manage consent,Update privacy consent,Write,User Accounts and Roles
Authenticate user: Manage consent,Update privacy consent,Exit,User Accounts and Roles
Authenticate user: Show sign-in error,Display sign-in failure,Entry,Google Identity Profile
Authenticate user: Show sign-in error,Display sign-in failure,Exit,Google Identity Profile
Manage user accounts,Update user account,Entry,User Accounts and Roles
Manage user accounts,Update user account,Read,User Accounts and Roles
Manage user accounts,Update user account,Write,User Accounts and Roles
Manage user accounts,Update user account,Exit,User Accounts and Roles
Manage user accounts: Assign user roles,Assign account role level,Entry,User Accounts and Roles
Manage user accounts: Assign user roles,Assign account role level,Write,User Accounts and Roles
Manage user accounts: Assign user roles,Assign account role level,Exit,User Accounts and Roles
Manage user accounts: Restrict posting access,Set posting restriction,Entry,User Accounts and Roles
Manage user accounts: Restrict posting access,Set posting restriction,Read,Moderation Flags and Guideline Hits
Manage user accounts: Restrict posting access,Set posting restriction,Write,User Accounts and Roles
Manage user accounts: Restrict posting access,Set posting restriction,Exit,User Accounts and Roles
Browse corridor status,Load corroborated stop status,Entry,Corridors and Boarding Stops
Browse corridor status,Load corroborated stop status,Read,Corridors and Boarding Stops
Browse corridor status,Load corroborated stop status,Read,Stop Observations
Browse corridor status,Load corroborated stop status,Read,Corridor Sponsor Placements
Browse corridor status,Load corroborated stop status,Exit,Stop Observations
Browse corridor status: View corridor map and feed,Load directional corridor feed,Entry,Corridors and Boarding Stops
Browse corridor status: View corridor map and feed,Load directional corridor feed,Read,Corridors and Boarding Stops
Browse corridor status: View corridor map and feed,Load directional corridor feed,Read,Corridor Sponsor Placements
Browse corridor status: View corridor map and feed,Load directional corridor feed,Exit,Corridors and Boarding Stops
Browse corridor status: Browse offline stop directory,Load cached stop directory,Entry,Corridors and Boarding Stops
Browse corridor status: Browse offline stop directory,Load cached stop directory,Read,Corridors and Boarding Stops
Browse corridor status: Browse offline stop directory,Load cached stop directory,Exit,Corridors and Boarding Stops
Submit stop observation,Record stop observation,Entry,Stop Observations
Submit stop observation,Record stop observation,Read,Corridors and Boarding Stops
Submit stop observation,Record stop observation,Read,Pilot Settings
Submit stop observation,Record stop observation,Read,User Accounts and Roles
Submit stop observation,Record stop observation,Write,Stop Observations
Submit stop observation,Record stop observation,Exit,Stop Observations
Submit stop observation: Verify stop proximity,Check foreground stop geofence,Entry,Device Foreground Location Fix
Submit stop observation: Verify stop proximity,Check foreground stop geofence,Read,Corridors and Boarding Stops
Submit stop observation: Verify stop proximity,Check foreground stop geofence,Read,Pilot Settings
Submit stop observation: Verify stop proximity,Check foreground stop geofence,Exit,Corridors and Boarding Stops
Submit stop observation: Confirm active observation,Record observation confirmation,Entry,Stop Observations
Submit stop observation: Confirm active observation,Record observation confirmation,Read,Pilot Settings
Submit stop observation: Confirm active observation,Record observation confirmation,Read,User Accounts and Roles
Submit stop observation: Confirm active observation,Record observation confirmation,Write,Stop Observations
Submit stop observation: Confirm active observation,Record observation confirmation,Exit,Stop Observations
Submit stop observation: Enforce submission cooldown,Check account submission cooldown,Entry,Stop Observations
Submit stop observation: Enforce submission cooldown,Check account submission cooldown,Read,Stop Observations
Submit stop observation: Enforce submission cooldown,Check account submission cooldown,Read,Pilot Settings
Submit stop observation: Enforce submission cooldown,Check account submission cooldown,Exit,Stop Observations
Corroborate and purge observations,Recalculate stop corroboration,Entry,Stop Observations
Corroborate and purge observations,Recalculate stop corroboration,Read,Stop Observations
Corroborate and purge observations,Recalculate stop corroboration,Read,Pilot Settings
Corroborate and purge observations,Recalculate stop corroboration,Exit,Stop Observations
Corroborate and purge observations: Publish corroborated status,Return corroborated field status,Entry,Corridors and Boarding Stops
Corroborate and purge observations: Publish corroborated status,Return corroborated field status,Read,Stop Observations
Corroborate and purge observations: Publish corroborated status,Return corroborated field status,Read,Pilot Settings
Corroborate and purge observations: Publish corroborated status,Return corroborated field status,Exit,Stop Observations
Corroborate and purge observations: Purge expired observations,Purge expired transient records,Entry,Pilot Settings
Corroborate and purge observations: Purge expired observations,Purge expired transient records,Read,Stop Observations
Corroborate and purge observations: Purge expired observations,Purge expired transient records,Write,Stop Observations
Moderate flagged observations,Load moderation queue,Entry,Moderation Flags and Guideline Hits
Moderate flagged observations,Load moderation queue,Read,Moderation Flags and Guideline Hits
Moderate flagged observations,Load moderation queue,Read,Stop Observations
Moderate flagged observations,Load moderation queue,Exit,Moderation Flags and Guideline Hits
Moderate flagged observations: Flag published field,Submit observation flag,Entry,Moderation Flags and Guideline Hits
Moderate flagged observations: Flag published field,Submit observation flag,Read,Stop Observations
Moderate flagged observations: Flag published field,Submit observation flag,Read,User Accounts and Roles
Moderate flagged observations: Flag published field,Submit observation flag,Write,Moderation Flags and Guideline Hits
Moderate flagged observations: Flag published field,Submit observation flag,Exit,Moderation Flags and Guideline Hits
Moderate flagged observations: Review flag and issue hit,Resolve flag and record hit,Entry,Moderation Flags and Guideline Hits
Moderate flagged observations: Review flag and issue hit,Resolve flag and record hit,Read,Stop Observations
Moderate flagged observations: Review flag and issue hit,Resolve flag and record hit,Write,Moderation Flags and Guideline Hits
Moderate flagged observations: Review flag and issue hit,Resolve flag and record hit,Write,Stop Observations
Moderate flagged observations: Review flag and issue hit,Resolve flag and record hit,Exit,Moderation Flags and Guideline Hits
Manage pilot operations,Update pilot settings,Entry,Pilot Settings
Manage pilot operations,Update pilot settings,Write,Pilot Settings
Manage pilot operations,Update pilot settings,Exit,Pilot Settings
Manage pilot operations: Configure corridors and geofences,Save corridor and stop geofence,Entry,Corridors and Boarding Stops
Manage pilot operations: Configure corridors and geofences,Save corridor and stop geofence,Write,Corridors and Boarding Stops
Manage pilot operations: Configure corridors and geofences,Save corridor and stop geofence,Write,Corridor Sponsor Placements
Manage pilot operations: Configure corridors and geofences,Save corridor and stop geofence,Exit,Corridors and Boarding Stops
Manage pilot operations: View aggregate pilot metrics,Load aggregate pilot metrics,Entry,Aggregate Pilot Tallies
Manage pilot operations: View aggregate pilot metrics,Load aggregate pilot metrics,Read,Aggregate Pilot Tallies
Manage pilot operations: View aggregate pilot metrics,Load aggregate pilot metrics,Read,Corridors and Boarding Stops
Manage pilot operations: View aggregate pilot metrics,Load aggregate pilot metrics,Exit,Aggregate Pilot Tallies
View cooperative dashboard,Load cooperative corridor dashboard,Entry,Cooperative Subscriptions
View cooperative dashboard,Load cooperative corridor dashboard,Read,Cooperative Subscriptions
View cooperative dashboard,Load cooperative corridor dashboard,Read,Corridors and Boarding Stops
View cooperative dashboard,Load cooperative corridor dashboard,Read,Stop Observations
View cooperative dashboard,Load cooperative corridor dashboard,Exit,Stop Observations
```
