# Middle Tennessee Corridor Map

Interactive visualization of road corridor traffic data within 60 miles of downtown Nashville.

**[Open the map](https://angelb12377-boop.github.io/nashville-corridor-map/)**

## Layers

- **60-mile boundary** - dashed reference line around downtown Nashville
- **Filtered corridors** - road segments with current daily traffic >= 18,000 vehicles, color-graded by volume
- **Growth stations** - traffic-count stations with 5-year growth rate >= 3% and a consistent trend
- **Emerging clusters** - ranked points of interest, numbered by fit score
- **Operating shops (11)** - reference locations with 2-mile buffer rings

## Data sources

- TDOT Traffic Lines feature service (segment AADT, current year)
- TDOT TCDS station archives (annual AADT histories, 1985-2025)

Generated 2026-05-18.
