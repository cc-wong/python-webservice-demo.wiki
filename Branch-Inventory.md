# Main branches
| Name | Description |
| --- | :--- |
| master | Default branch. Code base of the latest production release. |
| next-version | The branch for changes for the next production release.<br>To be merged to `master` upon production release. |

## Enhancements in `next-version`
1. New option to simulate webservice call delay in `/getSumoHonbashoSchedule`, controlled by environment variable `SIM_DELAY_HONBASHO_SCHEDULE`.
   - To be used in the local development environment only.
   - Designed to support other endpoints in the future.

# WIPs
To be merged to `next-version` once ready to be released.
| Name | Description |
| --- | :--- |
| (nil) | (nil) |