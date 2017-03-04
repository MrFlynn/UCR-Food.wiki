# Description:
This file describes the JSON data format this application saves to the Rethink database.

# Data Format:
`{
  "generated_time": <time-in-seconds>,
  "updated_time": <null-or-time-in-seconds>,
  "uuid": <base-64-uuid>,
  "source_url": <source-url>,
  "menu_date": <day-month-year>,
  "location_data": {
    "location_name": <location-name>,
    "location_num": <location-number>,
  },
  "data": <list-of-menu-objects>
}`