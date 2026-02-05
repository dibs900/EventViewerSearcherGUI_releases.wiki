📅
Searching by Date Range
Use Case: View all events within a specific time period to investigate issues or analyze activity patterns.

Example: A service experienced an issue at 2:30 PM. You want to see all events from 2:20 PM to 2:40 PM to identify what happened before, during, and after the incident.

Quick Method: Right-click any date/time in the search results to automatically set "Before" and "After" dates, then manually adjust the times (e.g., ±10 minutes around the event).
Method 1: Manual Date/Time Entry
Load Your Log File
Click the selectfile button and browse to your .evtx file
Clear Previous Filters
Click Untick Filters to start with a clean search
Set Date/Time Range
In the Specific Search panel, manually enter your desired start and end dates/times:
More than: Set the earliest date/time to include
Less than:Set the latest date/time to include
Execute Search
Click Search Event Log (F5) to display events within your specified range
Refine as Needed
Right-click any column value to add additional include or exclude filters, then search again
Method 2: Context Menu (Recommended)
Load and Search
Load your log file and click Search Event Log (F5) to view all events
Find Your Reference Point
Locate an event near the time period you want to investigate
Set Date Range from Results
Right-click on the Time column of that event and select:
Set Before Date: Copies the date/time to "Less than" field
Set After Date: Copies the date/time to "More than" field
Adjust Time Window
Manually edit the times in the Specific Search panel (e.g., subtract 10 minutes from "After" and add 10 minutes to "Before")
Execute Search
Click Search Event Log (F5) to view events within your adjusted time window
💡 Pro Tip: Reducing Noise

When dealing with high-volume logs, filter out irrelevant events first using exclusion filters:
Data (Don't Include): Exclude common informational messages like "Log was backed up"
Provider (Don't Include): Exclude verbose providers that clutter results
Match Type: Change from Equals to Like for broader exclusions

Example: To exclude all SQL backup success messages (which may span multiple databases), use Like with "backup successfully processed" in the Data (Don't Include) filter.