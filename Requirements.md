 # Authentication

Users can authenticate using either:
- Google
- or standard sign in method (email & password)

# Devices

A new page to manage devices will be added which can be navigated to from the main navigation.

## Add a Device

From the device page, there will be a button to add a new device.  This button will either be a "plus" icon or a button with the text "Add New".  Clicking the New button will start the process to enter device details in the following steps:

### Step 1: Choose or Add Device Model

The first part of adding a device is to add or select an existing device model.  The page should display two separate sections: 
- "Select existing model", with search textbox and a disabled "Continue" button
- A button with the text "Add new model"

separated by the text  "Or".

#### Select Existing Model

When selecting an existing model, the user may enter a key phrase to search for.  The results area will be located directly under the key phrase search text box and should only be visible when text is entered in the search.  The "Continue" button should be below the results area, disabled if no results and enabled if there is a selected model.  Search results will come from both public device models (flagged as public across all users) and private devices for the current user.  The search form should include a checkbox to show or hide public models.  If there are no results for text entered, the results area should show the text "No matches found".  If matches exist, a list of matching device models should auto populate and filter as the user continues to type.  The user may then select an existing device model and click the "Continue" button at the bottom of the form.

#### Add New Model

If the user decides to enter a new model, they must click the "Add new model" button, which will direct them to the new
model page.  The user may enter a new Model with the fields:
 - Model Number (Required)
 - Device Type (From configured device types)
 - Notes
 - Public (checkbox)
 - Upload Image (1x empty)



When a user selects to upload an image, the system will upload the image and save it to an image repository for this user.  
