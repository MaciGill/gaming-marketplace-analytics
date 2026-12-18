# ADR-002: Geolocation Modeling

## Status

Accepted

## Context

The source geolocation dataset contains 1,000,163 records.

The analysis identified:

- 261,831 identical rows.
- Multiple geographical observations per ZIP prefix.
- 8,556 ZIP prefixes associated with multiple cities.
- 8 ZIP prefixes associated with multiple states.
- Different spellings of city names.

A simple ZIP-to-location relationship would therefore be insufficient.

## Decision

The analytical geographical dimension will use the following grain:

One row per ZIP_CODE_PREFIX + NORMALIZED_CITY + STATE.

The dimension will contain:

- GEOGRAPHY_KEY
- ZIP_CODE_PREFIX
- CITY
- CITY_NORMALIZED
- STATE
- LATITUDE
- LONGITUDE

Latitude and longitude will initially be calculated as averages within each location group.

Original geographical observations will remain available in RAW.

ZIP prefixes will be stored as strings to preserve leading zeros.

## Consequences

Positive:

- Reduced data volume.
- Deterministic geographical keys.
- Preservation of different cities and states.
- Easier integration with customer and seller dimensions.

Negative:

- Average coordinates are representative points, not necessarily geographical centroids.
- Source inconsistencies may remain.
- City normalization can introduce naming collisions.

## Future Considerations

- Evaluate coordinate outliers.
- Introduce geographical quality flags.
- Consider a more authoritative geographical reference dataset.
- Validate geographical mappings against external reference data.