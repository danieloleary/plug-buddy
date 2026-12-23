# Plug Buddy share package: data exposure audit

Full OODA audit run Dec 23, 2026, before any public release. Gate rule: the
public GitHub repo (workstream 3) only proceeds if this audit passes clean.

## Observe: what was enumerated

- Every file in this package: README.md, SETUP-RECIPE.md, AGENTS.md,
  SHARE-POST-DRAFT.md, and all four screenshots.
- The demo Space source: the full exported page HTML (94,720 bytes),
  including embedded image data, alt text, title, and every visible number.
- Image metadata: EXIF and PNG text chunks on all four screenshots.
- Demo Space sharing state: no collaborators, no public link.
- Filenames, folder names, and alt text, not just body copy.

## Orient: the hunt list

Searched for, as literal strings and patterns:

- Real charging history: total session count, total spend, total kWh, and
  every per-year and per-site figure from the real exports.
- Real rates: the real home rate per kWh, the real current-year Supercharger
  rate, the utility rate-plan name, and the utility by name.
- Real places and people: the real home town, the real family charging town,
  family members' first names, and the family surname outside the approved
  brand (see notes).
- Identifiers: VIN fragments, the real odometer reading, real session
  dates, email addresses, phone numbers, home street address.
- Infrastructure: tailnet host and network names, home-server file paths,
  home-directory and workspace paths, the real stack ports, the TeslaMate
  car id, credentials registry references, API key names.
- Routine and location signals: anything that places the house, names a
  school or workplace, or describes when the house is empty.

## Decide / Act: results

| Check | Result |
| --- | --- |
| Package docs, full-text hunt | PASS. Zero hits on every item above. |
| Demo page HTML, full-text hunt | PASS. Zero hits. The only near-match ("PGe") was a random substring inside base64 image data, confirmed by context. |
| Demo numbers enumerated | PASS. All synthetic: the demo session percent, range, charge rate, energy, session cost, per-place prices, and efficiency figure are round invented numbers. Internally consistent, none trace to real figures. No odometer exists anywhere in the demo. |
| Screenshot contents (viewed) | PASS. Synthetic data only; places are Home, Family, Supercharger. |
| Image metadata (EXIF / PNG chunks) | PASS. All four screenshots carry no EXIF and no text chunks. |
| Alt text and page title | PASS. "Black Tesla Model Y in side profile against a dark studio backdrop"; title is "Plug Buddy". |
| Demo sharing state | PASS. No collaborators, no public link. |
| Filenames | PASS. Generic demo names, no personal identifiers. |

## Notes (not exposures)

1. The brand name in the README is the owner's already-public brand, used
   on his published npm packages and website. Intentional branding, not a
   data leak.
2. A first-person announcement draft (not included in this repo) mentions
   the generic device type the stack runs on at home. It stays unpublished
   until the owner approves it.
3. The demo Space's internal slug contains the private instance's codename.
   The Space is unshared with no public link, and the slug appears nowhere
   in this package or the repo.

## Verdict

PASS. No real charging data, rates, places, people, identifiers, or
infrastructure details exist in the package or the demo. Nothing needed
fixing, so nothing was changed. The GitHub gate is open.
