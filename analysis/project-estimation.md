# Project Estimation (IFPUG-FPA)

TITLE: Development of a Web and Android-based Privacy-Preserving Crowdsourced Bus Sighting Platform using Next.js, React, TypeScript, Tailwind CSS, and Supabase for Sogod–Ormoc Metro Bus Commuters
TEAM: Astrolab

## Estimate

```
# Project Estimation (Target)
Pasada

## Data List
Data Group,Function Code,DET,RET
User Accounts and Roles,ILF,8,2
Corridors and Boarding Stops,ILF,11,3
Pilot Settings,ILF,6,1
Stop Observations,ILF,9,2
Moderation Flags and Guideline Hits,ILF,10,2
Corridor Sponsor Placements,ILF,6,1
Cooperative Subscriptions,ILF,6,1
Aggregate Pilot Tallies,ILF,7,1
Google Identity Profile,EIF,4,1
Device Foreground Location Fix,EIF,4,1

## Process List
Process,Function Code,DET,FTR
Authenticate user,EI,6,2
Authenticate user: Manage consent,EI,5,1
Authenticate user: Show sign-in error,EO,3,1
Manage user accounts,EI,7,1
Manage user accounts: Assign user roles,EI,4,1
Manage user accounts: Restrict posting access,EI,5,2
Browse corridor status,EO,9,3
Browse corridor status: View corridor map and feed,EQ,8,2
Browse corridor status: Browse offline stop directory,EQ,6,1
Submit stop observation,EI,9,4
Submit stop observation: Verify stop proximity,EO,6,3
Submit stop observation: Confirm active observation,EI,6,3
Submit stop observation: Enforce submission cooldown,EO,4,2
Corroborate and purge observations,EO,8,2
Corroborate and purge observations: Publish corroborated status,EO,8,3
Corroborate and purge observations: Purge expired observations,EI,4,2
Moderate flagged observations,EI,7,3
Moderate flagged observations: Flag published field,EI,6,3
Moderate flagged observations: Review flag and issue hit,EI,8,3
Manage pilot operations,EI,9,4
Manage pilot operations: Configure corridors and geofences,EI,10,3
Manage pilot operations: View aggregate pilot metrics,EO,7,2
View cooperative dashboard,EO,9,3
```
