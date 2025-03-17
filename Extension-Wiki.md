# File Location:

The files required for the extension can be found under _/frontend/public_ and are namely _manifest.json_ (which the old version can be temporarily found in _frontend/public/deprecated_), _popup.html_ (loads the popup page), _popup.js_ (popup scripts) and _background.js_ (background script). Without these pieces, the extension won't unpack/load properly.

# Setup:
## Step 1: Build the react project
Because the extension related files are contained in _/public_, the react project build will contain all the necessary files for the extension
## Step 2: Turn on chrome developer mode
Go to _chrome://extensions/_ and toggle _Developer mode_ in the top right corner
## Step 3: Load unpacked extension
Click on the newly appearing _Load unpacked_ button in the top left of the page
Select the _/frontend/build_ folder containing the built react project
## Step 4: Verify the extension
The extension should appear as the top entry under _All Extensions_ at the center of the page.
Clicking on _Details_ shows specific extension permissions
Clicking on _Remove_ will remove the extension from your browser
Toggling the toggle on the bottom right corner of the extension will disable/enable it

# Using the extension
## Step 1: Locate the extension
The extension will either be visible at the top right corner of your chrome browser, or you can find it by clicking the puzzle piece icon in that very same corner
## Step 2: Open the popup
Clicking on the extension's icon will open the popup in the top right corner of the screen.
## Step 3: Access the web app
Pressing the button inside the popup will load the web app into a new tab.

# Errors:
You can see errors by clicking the _Errors_ button in the same location as the _Details_ and _Remove_ buttons at _chrome://extensions/_
This button only appears after errors are found during execution.


# Liam's page
# Setup:
## Step 1: Build the react project: "npm run build"
Because the extension related files are contained in _/public_, the react project build will contain all the necessary files for the extension
## Step 2: Turn on chrome developer mode
Go to _chrome://extensions/_ and toggle _Developer mode_ in the top right corner
## Step 3: Load unpacked extension
Click on the newly appearing _Load unpacked_ button in the top left of the page
Select the _/web-extension/dist folder containing the built react project
## Step 4: Verify the extension
The extension should appear as the top entry under _All Extensions_ at the center of the page.
Clicking on _Details_ shows specific extension permissions
Clicking on _Remove_ will remove the extension from your browser
Toggling the toggle on the bottom right corner of the extension will disable/enable it