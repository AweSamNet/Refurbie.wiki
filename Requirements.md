 # Authentication

Users can authenticate using either:
- Google
- or standard sign in method (email & password)

# Devices

A new page to manage devices will be added which can be navigated to from the main navigation.

## Add or Edit Device

The Device form is used to either add or update an existing device in the user's inventory.  This device is always private and is never shared across users as it contains information regarding the physical device versus just the information pertaining to this device's model.  This device should represent a Device that is either currently or has previously been in the user's possession.  

## Add a Device

From the device page, there will be a button to add a new device.  This button will either be a "plus" icon or a button with the text "Add New".  Clicking the New button will start the process to enter device details in the following steps:

Fields go here

# NEEDS FIXING ^

## Device Models

A new page to manage a user's Device Models will be added which can be navigated to from the main navigation.

### Add or Edit Device Model

 The page should display two separate sections: 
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

When finished, the user may click "Continue" to continue to the "Device Model Assembly Phases" page.

#### Device Model Assembly Phases

An assembly phase is any phase of the device model's assembly which can be represented by a picture.  For example, In order to remove the bottom casing of a laptop, there may be various steps to take before the casing can be removed.  This is a phase that can be represent with an image of the laptop turned upside down with the case on.  The next phase might be what the laptop looks like with the case off, still upside down.  

#### Assembly Phase

An Assembly phase will have an image selector to upload the image as well as a text area to briefly describe the phase. When the user uploads an image, it should be saved in the image repository.  Once an image has been selected, it should be displayed beneath the image selector taking roughly half the content area.  When replacing the image for a phase, each time the image is replaced before clicking Save/Continue, the page should note all of the uploaded images that are not being used anymore, so that when the user saves the page these files can be removed from the image repository.

On the right side of the selected image There should be a box to contain the steps of this phase.  If there are no steps yet, the text "Please add some steps" should be displayed within it.  Beneath the steps box, there should be an "Add Step" button.  When the user clicks the "Add Step" button, the Assembly Phase Step form should replace the Step list.

When the user clicks the edit icon on an existing step, the Assembly Phase Step form should replace the Step list and should be populated with the details of the step.

When the user clicks and drags the reorder icon of an existing step, they can reposition the order of the step in relation to the others.

When the user has completed all steps in the Assembly Phase, they may click the "Continue" button and continue to the Device form.

#### Assembly Phase Step

A "Step" is simply a single instruction to follow for a given Phase.  As such the user may write a description (instruction) for a step and may optionally continue to add markers for the step.

The Step may also be linked to a part (e.g. a screw) or a set of parts (e.g. a screw and respective washer).  The part selection area should have 2 sections, an area to list the linked parts, and an Add Part area.  

Each part in the linked Parts section, should display a thumbnail of the part, the part name, an edit icon and a "x" delete icon.  The parts section should only show 3 parts maximum with scrolling enabled. 

The part delete icon should prompt the user that the part will be removed from this step, while clicking the edit icon will open the Part dialog with the part details pre-populated. 

Below the Parts list, there should be a button "Add Part".  Clicking this button should open the Add Part dialog, which will allow the user to search for a part, select a part already linked to this model, or add a new part. 

#### Add Part Dialog

The Add Part dialog is broken into three sections: the search filter textbox, the results area and the "Add New Part" section.

By default, the results area should be populated with any parts that are already associated to this device model so that the user can quickly select an existing part.  Once the user starts typing, the results area should be populated with/filtered to parts that match the search text.  Parts already linked to this device model should appear that the top of the results list, while public and private unlinked parts should appear below.  Once the user clicks the "Add" button, the dialog should close and the part should be added to the Assembly Phase Step.

If the user is unable to locate a pre-existing part, they may add a new one by clicking the "Add New Part" button.  The Add Part Dialog content should be replaced by an empty Part form.  Once complete, the user may click the "Add" button to close the dialog and have the new part added to the Assembly Phase Step's parts.

#### Parts

The Part form should consist of the Name, Part Number and the image selection controls.  If the form is in "Add" mode, the save button should have the text "Add Part".  If the form is in "Edit" mode, the button save should have the text "Save".

Once an image has been selected, the uploaded image will be saved to the image repository. If the image has been changed from a previous one, the form should note all the unused images. On saving or on cancelling the part save, all unused images should be removed from the image repository.

#### Markers

A Marker highlights a certain position on the phase image in the form of a circle and is linked to an Assembly Phase Step.  

The user can place one or many markers on an image by selecting an existing step and clicking on the image.  In the event that a step is selected, all markers not related to the step will be cleared off the Phase image, and all markers associated to the selected step will be loaded onto the Phase image with the respective size and position.  

Clicking the image will add a resizable circle (a marker), with an "x" icon on the top right, a "transform" or "zoom" icon on the bottom right, and a "drag handle" icon on the top left of the Marker.

The user may move the Marker to another position within the bounds of the Phase image by clicking and dragging a Marker's "drag handle" icon.  Releasing the drag handle sets the new position of the marker.  

A marker may be enlarged or reduced in size by clicking and dragging the transform icon.  Releasing the icon will set the marker's size.

A marker may  be removed by clicking the "x" icon of a marker. 

#### Public Device Models

TBD

#### Contacts

