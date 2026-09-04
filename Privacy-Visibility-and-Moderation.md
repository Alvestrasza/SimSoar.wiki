# Privacy, visibility, and moderation

## Flight visibility

- **Public:** discoverable and eligible for public features.
- **Unlisted:** direct-link access without public listing.
- **Private:** owner and authorized administrative access only.

Visibility is only one part of access control. A flight must also be active and approved to appear in public rankings, APIs, previews, embeds, competitions, leagues, segments, and community features.

## Moderation states

- **Approved:** normal behavior according to visibility.
- **Hidden:** removed from public presentation while retained for review.
- **Rejected:** not eligible for public features.
- **Deleted:** owner-facing and administrative behavior depends on whether deletion is reversible or permanent.

Moderators may add a note explaining a restriction. Owners cannot override a moderation restriction by changing visibility.

## IGC and image data

IGC files may reveal routes, times, callsigns, and simulator metadata. Choose visibility deliberately. Images and stories inherit the flight's access boundary.

## Public API boundary

The API excludes private, unlisted, moderated, and deleted flights. It does not expose email addresses, upload paths, hashes, moderation notes, or account data.
