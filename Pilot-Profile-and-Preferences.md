# Pilot profile and preferences

## Profile fields

- **Username** and **email address** come from the identity provider and are read-only in SimSoar.
- **Callsign** is required, unique, and limited to letters, numbers, underscore, and hyphen.
- **Home airfield** accepts an ICAO code, an airfield name with location, or decimal coordinates.
- **Favorite aircraft**, **country**, and **about me** are optional public profile details.
- **Prefer home airfield on the home page map** makes that location the initial map focus. Otherwise, SimSoar may request the browser location first.

## Preferences

You can choose:

- system, light, or dark appearance;
- preferred simulator;
- metric or imperial units;
- default leaderboard category;
- standard, satellite, or terrain map mode;
- home feed scope: all public flights, your public flights, or followed pilots;
- optional simulator and competition-class filters for the home feed.

## Your flights

The lower part of the profile page lists your recent flights. Depending on moderation state, you can open a flight, change its visibility, edit its metadata, or delete it. Moderation restrictions can disable visibility changes while still allowing owner deletion.

## Callsign synchronization

Saving a callsign updates the central identity profile before SimSoar stores the local profile change. If the central update fails, SimSoar leaves the local profile unchanged.
