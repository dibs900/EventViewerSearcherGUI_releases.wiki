🚀
Getting Started with Event Viewer Searcher GUI
Dramatically simplify the process of filtering, searching windows event viewer logs.

📦 Installation and Initial Setup
✨ Run the installer!
This installs a self contained program and associated help files.
Before You Start
System Requirements
Ensure your system runs Windows 10/Server 2016 or newer
Export the Event Log to search as a file
Right-click on the log in Windows Event Viewer → Save All Events As → Enter a filename → Save as .evtx file
Tip: recommended naming convention for Event log files: ComputerName_LogType_Date.evtx e.g. Server01_System_20231015.evtx
Tip: For remote machines, you can export event logs remotely using PowerShell or Event Viewer's "Connect to Another Computer" feature.
🖥️ The Main Interface
The application is organized into intuitive sections to streamline your searching/filtering of the events:

🔍
Specific Search
Primary area for custom searches by date/time, Type, Event ID, Data, or Provider
⚡
Common Search
Pre-configured searches for common scenarios like service restarts and multiple event IDs
📊
Log Information
Metadata of current event log including age of first record, log type, total event and source computer
📈
Records Per Day
Visualize event distribution by day
📁
Recent Log Files
Quick access to recently searched files with metadata
⚙️
Advanced settings
Set the Max records to return and timeout
📋
Results Pane
Searchable, sortable table of filtered events
🔃
Check for updates
Open to check for any available updates and to download the update
✨ Key Features Explained
Specific Search
Define custom search criteria including:

Search order:
• Order results Asending or Descending

Event Type:
• Filter by; Error, Warning, Information

Event ID:
• Filter by specific Event ID's

Date/Time Selection:
• Filter by date and time ranges from and to, defaults from the beginng of today to the end of today

Include records from both searches:
• Filter results that match both specific and common, or return records from both
e.g. return records from Common 'EventID 1074' server restart and also records Specific 'Provider' like Microsoft SQL Server

Data (Include):
• Filter within event data, mulitple values can be added to search which can be exact matches or like e.g. 'Login failed for user'

Data (Don't include):
• Filter within event data, to not include these records: mulitple values can be added to search to reduce the amount of records returned e.g. 'Log was backed up' Like, 'BACKUP DATABASE successfully' Like, 'DBCC CHECKDB' Like, reduces down the search results of events know do not want to return to allow focus on other events

Provider (Include):
• Filter with event Provider, only show records that match these providers in the list, these also can be exact or like

Provider (Don't Include):
• Filter with event Provider to not include these records, similar to data i.e. can add mulitple providers that are currently returning quite a few recorsd in the search if do not want to see these records
Pro Tip: Right-click any column in the results to quickly add that value to your search filters!
Common Search Quick Actions
Pre-configured searches that can be customized:

Right click any of the common searches below to change the search criteria e.g. Event IDs, Provider names, Event Data etc

Event IDs:
• Search for several events simultaneously, pre configured for server restart events

Provider/Data/Services:
Event Data (Like):
• Search for event data that contains (like) the value

Provider (=):
• Search for specific provider that is the same as the value
NOTE: this significantly improves search times

Service Restarts (Like):
• Returns all events with provider name like
e.g. records returned if entered 'Service1' then any event that contains provider Service1 e.g. Service1 FTP, Service1 Web, Service 1 API
and also has data that includes, service entered stopped state, service entered running state, service stopped succesfully, sent a start control, sent a stop control

Service Restarts (=):
• Returns only events with exact provider name match
e.g. records returned if entered 'Service1' then only events that have provider name exactly Service1
and also has data that includes, service entered stopped state, service entered running state, service stopped succesfully, sent a start control, sent a stop control

Log Information
Displays comprehensive metadata:

• Earliest and latest log entry dates
• First record age based on todays date e.g. 121 days ago
• Event log type (Application, System, etc.)
• Total events in the log file
• Source computer name
Records Per Day
View event sumamry with:

• Total records for each day
• Day of the week, this can assist with discovering patterns e.g. service appears to restart every Thursday, which coinsides with server restarts
Tip: Double-click a day to jump to those events in the main results pane
Recent Log Files
Track your search history:

• Last opened timestamp
• Log type, server name, date range, total events,
• Double-click to open that log file
Advanced Settings
Fine-tune search behavior:

Max Records:
• Limit the amount of records returned, the search will stop when the max records limit has been reached (default: 5000)

Max Runtime:
• Search timeout in seconds, if searching a large log or multiple criteria this value be increased (default: 15 seconds)
Results Pane
All event data based on the search criteria:

• Contains the event data records, right-click on any column to add assoicated search selection criteria, copy cell contents, perform a new search
Check for Updates
The application is being actively updated:

• Check for any updates available and download then install
• Contains release notes of what has changed/added/fixed in the new version
💡 Pro Tips
⌨️
Keyboard Shortcuts
F5 - Start search
Ctrl+C - Copy selected cell
🎨
Context Menus
Right-click any column for quick actions like adding to filters or setting date ranges
📊
Sort Results
Click column headers to sort. Use ASC/DESC setting to control default order
💾
Save Searches
Use Auto Save settings to persist your search configurations