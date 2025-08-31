# Baztekhan Self-Defense Martial Arts Tournament Registration

This is a registration system for the Baztekhan Self-Defense Martial Arts Tournament. It includes a frontend sign-up form that sends data directly to Google Sheets.

## Important Note About Running the Application

Due to browser security restrictions (CORS policy), the form must be run from a web server, not directly from the file system. Opening the HTML file directly in a browser (using file:// protocol) will result in a "Failed to fetch" error.

## Features

- `standalone.html` - A self-contained version that works without a backend
- Uses fetch API to send registration data directly to Google Sheets
- Requires a web server to run (due to CORS restrictions)
- Data is stored in your Google Drive as "Registration"

## Setup Instructions

1. Run the local web server using Python:
   ```
   cd "001 Sign Up Form"
   python -m http.server 8000
   ```
   or for Python 3:
   ```
   cd "001 Sign Up Form"
   python3 -m http.server 8000
   ```

2. Your browser should automatically open to `http://localhost:8000/standalone.html`
   - If it doesn't, manually navigate to this URL in your browser

3. Fill out the registration form and submit
4. Data is sent directly to Google Sheets via fetch API

## Alternative Methods to Run a Local Server

If you encounter issues with the Python server, you can try these alternatives:

### Using Node.js (if installed):
1. Install Node.js from [nodejs.org](https://nodejs.org/)
2. Install http-server globally:
   ```
   npm install -g http-server
   ```
3. Run the server:
   ```
   http-server . -p 8000
   ```

Then navigate to `http://localhost:8000/standalone.html` in your browser.

## Google Sheets Integration

To enable Google Sheets integration, you need to create a Google Apps Script that acts as a bridge between the form and your Google Sheet:

### Step 1: Prepare Your Google Sheet

1. Open your Google Sheet: https://docs.google.com/spreadsheets/d/1TkfsO3V6vHIT6_-KB1FC6G7X3QsyXD8WhjiX_pcsr14/edit?usp=sharing
2. Make sure you have edit access to this sheet
3. The first row should contain column headers: "Student Name", "Age", "School", "Instructor", "Guardian Name", "Timestamp"

### Step 2: Create a Google Apps Script

1. Go to https://script.google.com/
2. Click "New Project"
3. Replace the default code with the following:

```javascript
const SHEET_ID = '1TkfsO3V6vHIT6_-KB1FC6G7X3QsyXD8WhjiX_pcsr14';
const SHEET_NAME = 'Sheet1'; // Change this if your sheet has a different name

function doPost(e) {
  try {
    const sheet = SpreadsheetApp.openById(SHEET_ID).getSheetByName(SHEET_NAME);
    
    // Get the form data
    const studentName = e.parameter.studentName;
    const age = e.parameter.age;
    const school = e.parameter.school;
    const instructor = e.parameter.instructor;
    const guardian = e.parameter.guardian;
    const timestamp = new Date();
    
    // Append the data to the sheet
    sheet.appendRow([studentName, age, school, instructor, guardian, timestamp]);
    
    // Return success response
    return ContentService
      .createTextOutput(JSON.stringify({result: 'success'}))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    // Return error response
    return ContentService
      .createTextOutput(JSON.stringify({result: 'error', error: error.toString()}))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet() {
  return ContentService.createTextOutput("Success! The script is working.");
}
```

4. Click the "Save" icon (floppy disk) and give your project a name like "Baztekhan Registration"

### Step 3: Deploy the Script as a Web App

1. Click "Deploy" > "New deployment"
2. Click the gear icon and select "Web app"
3. Set the following options:
   - Description: "Baztekhan Registration Form"
   - Execute as: "Me"
   - Who has access: "Anyone" (or "Anyone with Google" for more security)
4. Click "Deploy"
5. In the popup, click "Allow" to grant the necessary permissions
6. Copy the "Web app URL" - this is what you'll use in the form

### Step 4: Update the Form with Your Script URL

1. Open `standalone.html` in a text editor
2. Find the line with `const scriptURL = 'https://script.google.com/macros/s/YOUR_DEPLOYED_SCRIPT_URL/exec';`
3. Replace the entire URL with your copied Web app URL
4. Save the file

### Step 5: Test the Form

1. Open `standalone.html` in a web browser
2. Fill out the form and submit
3. Check your Google Sheet to see if the data was added

### Alternative: Test Your Google Apps Script

You can also use the `test-google-script.html` file to test your Google Apps Script:

1. After running `npm start`, navigate to `http://localhost:8000/test-google-script.html` in your browser
2. Enter your Google Apps Script URL
3. Click "Test Script"
4. You should see a success message if everything is working correctly

## Project Structure

- `standalone.html` - Self-contained version with Google Sheets integration
- `index.html` - Original frontend page with registration form (deprecated)
- `styles.css` - Custom styles

## Data Storage

Registration data is sent directly to Google Sheets via fetch API. This means:
- Data is stored in your Google Drive
- No local storage or database required
- Real-time data collection