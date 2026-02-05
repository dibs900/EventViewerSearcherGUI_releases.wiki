⚙️
Tracking Service Restarts
Use Case: Monitor Windows service restart activity to identify stability issues, track scheduled restarts, or investigate unexpected service failures.

Service restart events help you understand application behavior and troubleshoot issues. This tutorial shows you two methods to find service restart patterns.

📋 Two Approaches to Choose From:

Method 1 (Quick): Use Common Searches for fast, pre-configured service filtering
Method 2 (Precise): Use Specific Search for fine-grained control over providers and event data
Method 1: Using Common Searches (Recommended for Speed)
Common Searches provide a quick way to find service restart events with minimal configuration. The search automatically looks for key service state changes like "entered stopped state," "started successfully," "sent a start control," and "sent a stop control."

Load Your Log File
Click the selectfile button and browse to your .evtx file (typically System log)
Clear Previous Filters
Click Untick Filters to start fresh
Configure Service Name
In the Common Searches section, locate the service restart options. Right-click on the service name field and select Edit Label to specify the service you want to track.
Exact Match (=): Searches for the exact service name only
Partial Match (Like): Finds services containing that text (e.g., "SQL" finds "MSSQLSERVER," "SQLAgent," etc.)
Execute Search
Click Search Event Log (F5) to display all restart-related events for that service
Analyze Results
Review the results to identify restart patterns. Look for frequency, timing, and any correlation with other system events.
Pro Tips for Common Searches:

Save Your Configuration: If you search for this service regularly, save the config file so it loads automatically on startup
Combine Searches: Check both "Service Restart" and "Server Restart" options to see if service restarts correlate with server maintenance
Method 2: Using Specific Search (Recommended for Precision)
Specific Search criteria give you fine-grained control, allowing you to target specific providers or filter by exact event data strings. This is ideal when you need more precise results or want to combine multiple search conditions.

Load Your Log File
Click the selectfile button and browse to your .evtx file
Clear Previous Filters
Click Untick Filters to start fresh
Set Provider Name
In the Provider (Include) section, enter the service's provider name:
Exact: Matches only that specific provider
Like: Matches any provider containing that text
Set Event Data Filter
In the Data (Include) section, enter search terms like:
service entered stopped state
service entered running state
started successfully
Choose Exact or Like matching as needed.
Execute Search
Click Search Event Log (F5) to display matching events
Visualize Patterns with Records Per Day
Navigate to the Records Per Day section or click the Records Per Day button to see restart frequency over time.

Screenshot showing Records Per Day chart with service restart patterns

What to Look For:
Regular patterns (e.g., restarts every Sunday for maintenance)
Unexpected restart spikes
Day-of-week correlations

Example Interpretation: The chart above shows the service stopped on three Sundays (11th, 18th, and 25th), indicating a weekly scheduled maintenance pattern.
Deep Dive into Specific Days
To investigate a particular day in detail, double-click on that date in the Records Per Day chart. This filters the main results to show only events from that day.

Screenshot showing detailed events for a specific day after double-clicking

Next-Level Analysis: To see what happened around a specific restart:
Right-click the event's Time column
Set "After Date" (a few minutes before the event)
Set "Before Date" (a few minutes after the event)
Uncheck Data: Include to temporarily disable data filters
Search again to see ALL events in that time window

This broader view reveals context—what else was happening when the service restarted?
💡 Advanced Filtering Tip:

If results contain too many irrelevant events, use exclusion filters to reduce noise:
Use Data (Don't Include) to filter out informational messages
Use Provider (Don't Include) to exclude chatty providers
Change match type to Like for broader exclusions

Example: Exclude SQL backup success messages with Like + "backup successfully" to focus on actual service issues.