# FAQ and troubleshooting

## I am redirected to Sign in

The requested feature requires an authenticated session. Sign in through the central identity provider and try again.

## I am signed in but cannot upload

Your account needs the Pilot role. Sign out and back in after an administrator changes roles so the session receives the new central role state.

## My IGC file is rejected

Check that it has an `.igc` extension, is within the displayed limits, contains enough valid B records, and has not already been uploaded. A permanently blocked hash cannot be uploaded again.

## The browser preview works but server upload fails

The preview is intentionally lightweight. The server performs authoritative validation, duplicate checks, permission checks, and storage operations.

## A flight is missing from a ranking

Confirm that it is public, approved, not deleted, inside the relevant time window, and matches simulator, class, club, or segment restrictions.

## A shared flight no longer opens

The owner may have changed visibility or moderation may have restricted or deleted the flight. Public metadata and embeds use the same access boundary.

## Airspace or wind results look wrong

Both are estimates. Airspace checks are two-dimensional and depend on imported data. Wind estimates depend on detected thermal drift and recording quality.

## A table is wider than my screen

Scroll horizontally inside the table card using the scrollbar at its bottom. The page itself should remain within the viewport.

## I found a defect

Record the page, language, browser, visible SimSoar version, expected behavior, and actual behavior. Do not attach private IGC files or personal data to a public issue. Open a report in the [issue tracker](https://github.com/Alvestrasza/SimSoar/issues).
