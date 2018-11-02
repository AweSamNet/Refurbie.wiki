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

If the user decides to enter a new model, they must click the "Add new model" button, which will direct them to the new
model page.  

#### Select Existing Model

When selecting an existing model, the user may enter a key phrase to search for.  The results area will be located directly under the key phrase search text box and should only be visible when text is entered in the search.  The "Continue" button should be below the results area, disabled if no results and enabled if there is a selected model.  Search results will come from both public device models (flagged as public across all users) and private devices for the current user.  The search form should include a checkbox to show or hide public models.  If there are no results for text entered, the results area should show the text "No matches found".  If matches exist, a list of matching device models should auto populate and filter as the user continues to type.  The user may then select an existing device model and click the "Continue" button at the bottom of the form to continue to the "Add New Device" page.

#### Device Model

The user may enter Model information with the fields:
 - Label: "Enter information about this device model.  Note that this is not specific to the device but only its model.  When saving a model publicly, only the information below will be visible and available for other users to use, as well as any associated assembly phases.  No device specific information is shared."
 - Model Number (Required)
 - Make/Brand (From configured Brands)
 - Device Type (From configured device types)
 - Notes
 - Make Private (checkbox)
 - Upload Image (1x empty) (Optional UNLESS set to public)
 - "Continue" button

When a device model is 'Public', it allows other users to view only this device model and related assembly phases, steps, parts and markers, but not any work order details or transactional information.

When a user selects an image to upload, the system will upload the image and save it to an image repository for this user (or publicly if public).  As soon as the image is selected to be uploaded, a new identical empty image selector should appear below the previous one.  As soon as an image is done uploading, the selection box should change to a text label link to the image and a "X" button signifying 'delete' should appear next to it with a tooltip of "Delete".  Deleting an image must both remove it from the form and also delete the uploaded file from the image repository.

When finished, the user may click continue to continue to the "Device Model Assembly Phases" page.

### Device Model Assembly Phases

#### Assembly Phase

#### Assembly Phase Step

#### Markers

#### Parts

### Step 2: Add New Device

#### Contacts

