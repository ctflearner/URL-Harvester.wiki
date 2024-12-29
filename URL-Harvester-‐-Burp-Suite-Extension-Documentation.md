

## Overview
URL Harvester is a Burp Suite extension that automatically captures and manages URLs encountered during web application testing. It specifically tracks URLs that are in the defined Burp Suite scope, providing a clean interface to view, manage, and export discovered endpoints.

## Features
- Automated URL harvesting from proxy traffic and target scope
- Real-time URL collection and display
- Duplicate URL filtering
- Built-in URL management interface
- Export functionality for harvested URLs
- URL count tracking
- Scope-aware collection

## Installation
1. Load the extension in Burp Suite:
   - Navigate to Extensions tab in Burp Suite
   - Click "Add" button
   - Select the compiled JAR file for URL Harvester
   - The extension will load and create a new tab named "URL Harvester"

## User Interface
The extension provides a graphical interface with the following components:

### Main Window
- Title: "URL Harvester"
- Size: 800x600 pixels

### Components
1. Status Bar (Top)
   - Displays current count of harvested URLs
   - Format: "URLs Harvested: X"

2. URL Display Area (Center)
   - Scrollable text area showing all harvested URLs
   - Read-only display
   - One URL per line

3. Control Panel (Bottom)
   - Save to File: Exports harvested URLs to a text file
   - Clear URLs: Removes all currently harvested URLs
   - Refresh Display: Updates the URL display

## Functionality

### URL Harvesting
- Automatically captures URLs from:
  - Proxy traffic
  - Target tool activities
- Only captures URLs that are:
  - Within defined Burp Suite scope
  - Not previously harvested
- Logs new URL discoveries to Burp's output

### URL Management
- Maintains unique URLs using HashSet data structure
- Prevents duplicate entries
- Real-time display updates
- Persistent storage during session

### Export Capabilities
- File export via standard file chooser dialog
- Saves URLs in plain text format
- One URL per line
- User-defined save location
- Success/failure notifications

## Technical Details

### Tool Integration
- Integrates with Burp Suite using Montoya API
- Registers as HTTP handler
- Monitors specific Burp tools:
  - Proxy
  - Target

### Scope Awareness
- Respects Burp Suite's scope settings
- Only harvests URLs that match scope rules
- Prevents out-of-scope URL collection

### Thread Safety
- Uses SwingUtilities.invokeLater for UI updates
- Thread-safe URL collection
- Synchronized access to shared resources

## Error Handling
- Graceful handling of file I/O errors
- User notifications for operation status
- Error messages for failed operations

## Best Practices
1. Define proper scope in Burp Suite before starting URL harvest
2. Regularly export harvested URLs to prevent data loss
3. Use Clear URLs function to start fresh collections
4. Monitor URL count to track progress

## Limitations
- Only captures URLs from Proxy and Target tools
- Requires manual export for persistence between sessions
- Limited to URLs within defined scope

## Troubleshooting
If URLs are not being harvested:
1. Verify target is in Burp Suite scope
2. Confirm extension is properly loaded
3. Check Burp Suite output logs for capture messages
4. Ensure proxy is properly configured

## Version Information
- Extension Name: URL Harvester
- API Compatibility: Burp Suite Montoya API
- UI Framework: Java Swing
