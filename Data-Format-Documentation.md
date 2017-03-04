# Description:
This file describes the JSON data format this application saves to the Rethink database.

# JSON Parameter Descriptions:
- `generated_time`: Time of first generation of the menu. Has the format of `<year>-<month>-<day> <hour>-<minute>-<second>.<milliseconds>`.
- `updated_time`: Time of last update to the menu. Has the format of `<year>-<month>-<day> <hour>-<minute>-<second>.<milliseconds>`.
- `uuid`: Random UUID based on `uuid.uuid4()`. This is meant for record keeping purposes and should protect against document collisions.
- `source_url`: Url encoded str for where the information in `data` was retrieved from.
- `menu_date`: Date for the current menu. Has the format of `<month>-<day>-<year>`.
- `location_data`: Array containing the two values below:
    - `location_name`: Name of the dining location where `data` was extracted from.
    - `location_num`: Numerical identifier of the dining location where `data` was extracted from.
- `data`: Actual menus for current menu document. Is an array.