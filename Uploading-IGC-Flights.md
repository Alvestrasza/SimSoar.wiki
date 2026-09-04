# Uploading IGC flights

## Permission

Uploading requires a signed-in account with the **Pilot** role. A signed-in user without that role can still browse SimSoar and edit a profile but cannot submit flights.

## Supported workflow

1. Open **Upload**.
2. Drop one or more `.igc` files into the upload area or select them with the file picker.
3. Review the browser-generated preview. It is an early convenience check, not the final validation.
4. Complete the callsign, simulator, registration, aircraft, competition class, visibility, and optional comment.
5. Submit the batch.
6. Review the result page, which separates successful and failed imports.

The default batch limits are 10 files, 10 MiB per file, and 50 MiB in total. Operators may configure lower or higher values within application safety ceilings; the upload page displays the effective limits.

## Simulator sources

- **Microsoft Flight Simulator 2024/2020:** export with an IGC-capable recorder add-on.
- **Condor 2:** export the flight from Condor after landing.
- **X-Plane 12/11:** use an IGC-capable plug-in.
- **Other:** accepted when the file contains a valid IGC structure and enough track records.

## Visibility

- **Public:** listed publicly and eligible for public rankings and community features when approved.
- **Unlisted:** accessible through its direct link but omitted from public directories and embeds.
- **Private:** available only to the owner and authorized administrators.

## Common rejection reasons

- missing or empty file;
- wrong extension or unsupported type;
- invalid IGC content or too few valid track points;
- duplicate file hash;
- too many files or excessive total size;
- a hash that remains blocked after administrative deletion;
- an internal processing error.

An upload is processed independently per file, so one invalid item does not erase successful items in the same batch.
