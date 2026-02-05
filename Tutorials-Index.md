<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tutorial: Analyzing Server Restarts - EVS GUI</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #f0f4f8 0%, #e0e8ef 100%); /* Light, professional background */
            padding: 20px;
        }
        
        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            overflow: hidden;
        }
        
        .header {
            /* Subtle blue gradient */
            background: linear-gradient(135deg, #a7b7eb 0%, #c1d3f0 100%); 
            color: #212529; 
            /* Reduced vertical padding for tighter header */
            padding: 25px 40px 15px; 
        }
        
        .header-title-row {
            display: flex;
            align-items: center;
            /* Reduced margin-bottom for less gap between title and paragraph */
            margin-bottom: 8px; 
        }

        .header-icon {
            font-size: 48px;
            margin-bottom: 0; 
            margin-right: 15px;
            flex-shrink: 0; 
        }
        
        .header h1 {
            font-size: 32px;
            font-weight: 600; 
            margin-bottom: 0;
        }
        
        .header p {
            font-size: 16px;
            opacity: 0.95;
            line-height: 1.6;
        }
        
        .content {
            padding: 40px;
        }
        
        .section {
            margin-bottom: 40px;
        }
        
        .section:last-child {
            margin-bottom: 0;
        }
        
        h2 {
            /* Styles applied to section headers */
            color: #4c68d7;
            font-size: 24px;
            margin-top: 40px; 
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #e9ecef; 
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
        }
        
        h3 {
            color: #212529;
            font-size: 18px;
            margin: 25px 0 15px;
            font-weight: 700;
        }
        
        p {
            margin-bottom: 15px;
            color: #495057;
        }
        
        /* New general image style for tutorials */
        .content img {
            max-width: 100%;
            height: auto;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            margin: 20px 0;
            display: block;
            border: 1px solid #e9ecef;
        }

        .tip-box {
            background: #e8f4f8;
            border-left: 4px solid #4a90e2;
            padding: 15px 20px;
            margin: 20px 0;
            border-radius: 4px;
        }
        
        .code {
            background: #f0f3ff;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: 'Courier New', monospace;
            font-size: 13px;
            color: #4c68d7;
            font-weight: 600;
        }
        
        ul {
            list-style: none;
            padding-left: 20px;
        }
        
        ul li {
            position: relative;
            margin-bottom: 8px;
            color: #495057;
        }
        
        ul li::before {
            content: '•';
            color: #4c68d7;
            font-weight: bold;
            display: inline-block;
            width: 1em;
            margin-left: -1em;
        }
        
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="header-title-row">
                <div class="header-icon">📝</div>
                <h1>Tutorial: Index</h1>
            </div>
            <p>Welcome! The Event Viewer Searcher GUI is designed to dramatically simplify the process of filtering, searching, and exporting relevant logs from the Windows Event Viewer across local and remote machines.</p>
        </div>
        
        <div class="content">
            
            <div class="section">
                <h2>Tutorials</h2>
                <p>Use the links on the left navigation for specific tutorials.</p>

            </div>
   
        </div>
    </div>
</body>
</html>
