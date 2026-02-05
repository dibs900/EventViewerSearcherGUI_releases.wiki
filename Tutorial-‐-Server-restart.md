🔄
Analyzing Server Restarts
Use Case: Identify when and why servers restart to track maintenance schedules, detect unexpected reboots, or investigate system stability issues.

Server restart events provide critical information for system administration and troubleshooting. This tutorial shows you how to quickly find and analyze restart patterns.

Don't Know the Event IDs? If you're unsure which Event IDs indicate restarts, select all the default Common Search filters first and review the results to identify the relevant IDs for your system.
Load Your Log File
Click the selectfile button and browse to your .evtx file
Clear Previous Filters
Click Untick Filters to start with a clean search
Select Server Restart Event IDs
In the Common Search tab, check one or more of the pre-configured server restart Event IDs:
Event ID 1074: User-initiated shutdown/restart
Event ID 41: System rebooted without cleanly shutting down first
Event ID 6005: Event log service started (boot up)
Event ID 6006: Event log service stopped (shutdown)
Screenshot showing the Server Restart filter options in Common Search tab
Execute Search
Click Search Event Log (F5) to display all restart events Screenshot showing search results with restart events displayed
Analyze Restart Patterns
Navigate to the Records Per Day section (in Common Search tab) or click the Records Per Day button to visualize restart frequency.

What to Look For:
Regular patterns (e.g., weekly maintenance windows)
Unexpected restarts on unusual days or times
Multiple restarts in a single day (potential issues)
Day-of-week correlations with scheduled maintenance
Screenshot of Records Per Day showing restart pattern analysis
📊 Interpreting the Example:

In the screenshot above, the Records Per Day data reveals a clear pattern: the server normally restarts every Saturday (likely scheduled maintenance). However, notice the two additional restarts on one particular day—this indicates either an unexpected event (crash, power failure) or manual intervention outside the normal maintenance window. This anomaly warrants further investigation.
Next Steps: Once you've identified unusual restart patterns, use the date range filtering (see the "Searching by Date Range" tutorial) to examine events immediately before and after the unexpected restarts to determine the root cause.