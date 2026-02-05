🚀
Quick Start Guide
Welcome! The Event Viewer Searcher GUI dramatically simplifies filtering, searching, and exporting Windows Event Viewer logs.

Follow these steps to quickly start searching your event logs:

Load Your Log File
Click the selectfile button and browse to your .evtx file
Review Log Information
Check the Log Info panel (in the Common Search tab) to understand your log's date range and content
Set Your Search Criteria
Choose Specific Search, Common Search, or both to define what you're looking for
Execute the Search
Click Search Event Log (F5) to display results in the main grid
Refine Your Results
Right-click any column value to quickly add it as an include or exclude filter
First Time Searching? If you previously searched a log file with filters, click Reset All Filters to start fresh with no search criteria applied.

⚠️ Understanding Search Logic: The Include only records that match both searches checkbox controls how Specific and Common searches combine:
Checked (AND logic): Returns only records matching ALL criteria from both searches
Unchecked (OR logic): Returns records matching ANY criteria from either search
Example: Search for specific data while always including server restart events (Event ID 1074)