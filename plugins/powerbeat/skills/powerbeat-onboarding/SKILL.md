---
name: powerbeat-onboarding
description: Help a new user connect Powerbeat and try the first questions. Use right after the Powerbeat plugin is installed or when the user asks how to get started with Powerbeat.
---

# Getting started with Powerbeat

1. The user signs in with their Powerbeat account when the assistant asks for
   access, and reviews the requested permissions on the Powerbeat consent
   screen. Read access covers all sites the account belongs to; device control
   additionally follows the user's role on each site.
2. Call `account_list_sites` and tell the user which sites you can see.
3. Suggest a first question, for example "What is my home using right now?"
   (`site_now_power_flow`) or "How much solar Energy did I generate today?"
   (`site_now_energy_today`).
4. Explain that device changes, such as starting to charge, always need the
   user's confirmation and that the user can disconnect the assistant at any
   time in Powerbeat under Account and Connected apps.

If `account_list_sites` returns no sites, the account has not set up a home
yet: point the user to the Powerbeat app to create a site and add devices.
