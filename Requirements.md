 # Authentication

Users can authenticate using either:
- Google
- or standard sign in method (email & password)

# Devices

See [definition](https://github.com/AweSamNet/Refurbie/wiki/Terminology#device).

A new page to manage devices will be added which can be navigated to from the main navigation.  This page will list devices that currently belong to the user as well as devices that are no longer in the user's possession (determined by the Device's Recipient field) in two separate sections.  

Above the device lists, there should be a button "Add New" which opens the "Add New Device" form.

Selecting the vertical ellipsis icon on device will reveal a menu with the following options:

- Edit
- Delete   

When the user clicks the Edit button, the device will be loaded into the Edit Device form and the form will be opened.

When the user clicks the Delete button, a confirmation prompt should be presented to the user before deleting the device.  When a device is deleted, it should only ever be a soft-delete in order to be able to maintain the history of a device.

## Add or Edit Device

The Device form is used to either add or update an existing device in the user's inventory.  This device is always private and is never shared across users as it contains information regarding the physical device versus just the information pertaining to this device's model.  This device should represent a Device that is either currently or has previously been in the user's possession.  

From the device page, there will be a button to add a new device.  This button will either be a "plus" icon or a button with the text "Add New".  Clicking the New button will start the process to enter device details in the following steps:

A device should have the following fields:
 - Device Model (See [Device Models](#device-models)) dropdown
 - Serial Number
 - Notes
 - Received From (Contact)
 - Recipient (Contact, Optional)
 - Status (chip tags)(Needs Format, Needs OS, Awaiting parts, etc...)
 
When expanding the Device Model dropdown, a search overlay will appear displaying the ["Select Existing Model" form](#select-existing-model-form).  Once a model has been selected, the overlay will close and the selected device model will appear in the dropdown control as "Manufacturer, Device Model"

When a user receives a device, they must enter who the device came from by entering it into the Received From field.  Clicking this field will open the [Contact Dialog](#contact-dialog).

Additionally, when the device is handed off to someone, that person must be entered into the Recipient field.

Status chips allows a user to associate various statuses to a device.  For example, a device might be formatted and might require a new OS.  In this case the user might chose to remove the "Needs Format" chip and replace it with the "Formatted" and "Needs-ChromeOS" chips.  A chip may only be removed or added to a device without limit.  To add a chip, the user must click in the Status text box and begin typing.  As the user types, a list of chips populates in a dropdown overlay with filtered possible options.  To complete the chip, the user may either select one of the available options, or enter a comma to separate the chip from the next one to enter.  The user may enter more than one chip at a time in this way. 

# Device Models

See [definition](https://github.com/AweSamNet/Refurbie/wiki/Terminology#device-model).

Device models are globally configured.  While any user may submit a device model that does not already exist, users trying to add operations must select an existing device models.  Any device models that are submitted must be approved by a moderator.  A user may enter operations on a device model that is pending approval, but if the moderator decides that the linked device model is a duplicate, then the moderator may reject the model but link all existing operations to the original device model.

A new page to submit Device Models will be added which can be navigated to from the bottom main navigation via link "Submit new device model".

A user's device model submissions may be viewed via the "My Device Models Submissions" page along with notable statistics and status.

## Submitting a Device Model

The user may submit Model information with the fields:
 - Label: "Enter information about this device model.  Note that this is not specific to the device but only its model.  Note that once submitted, the information entered below will be visible and available for other users to use, as well as any associated Operations that are published publicly.  No device specific information is shared."
 - Model Number (Required)
 - Make/Brand (From configured Brands)
 - Device Type (From configured device types)
 - Notes
 - Upload Images (Required)
 - "Submit Device Model" button
 - "Submit and Add Operation" button

When a device model is 'Public', it allows other users to view only this device model and related public Operations, parts and markers, but not any work order details or transactional information.

When a user selects an image to upload, the system will upload the image and save it to an image repository.  As soon as the image is selected to be uploaded, a new identical empty image selector should appear below the previous one.  As soon as an image is done uploading, the selection box should change to a text label link to the image and a "X" button signifying 'delete' should appear next to it with a tooltip of "Delete".  Deleting an image must both remove it from the form and also delete the uploaded file from the image repository.

When finished, the user may click "Submit and Add Operation" to continue to the "Device Model Operations" page.  Otherwise the user may select the  "Submit Device Model" button to submit the new Device Model and return to the "My Device Model Submissions" page.

## Select Existing Model Form

When selecting an existing model, the user may enter a key phrase to search for.  The results area will be located directly under the key phrase search text box and should only be visible when text is entered in the search.  The "Continue" button should be below the results area, disabled if no results and enabled if there is a selected model.  Search results will come from both published device models (global across all users) and the current user's submitted devices pending approval.  The search form should include a checkbox to show or hide public models.  If there are no results for text entered, the results area should show the text "No matches found" and a hyperlink next to the disabled "Continue" button should read "If you cannot find your device model, try submitting a new one."  

If matches exist, a list of matching device models should auto populate and filter as the user continues to type.  The user may then select an existing device model and click the "Continue" button at the bottom of the form to continue to the calling page.

# Operations

See [definition](https://github.com/AweSamNet/Refurbie/wiki/Terminology#operation).

A new page to view and manage a users Operations is needed.  At the top of the page, there should be a "Add Operation" button which opens the "Add Operation" form.  

This page will show a list of all Operations this user has created and their current statuses: Draft, private, published, etc... 

Each item should have a vertical ellipsis which when clicked displays the following options:
- an "Edit" option
- a "Publish" option
- a "Delete" option

Clicking the Edit option will load the Operation into and show the Edit Operation form.
Clicking the Delete option will prompt the user to confirm and if confirmed, delete the operation.

Publishing an operation makes it available to all users.  Furthermore, when a user edits a published Operation that is owned by the user, the changes do not affect the published version until the user clicks the "Publish" button again.  Finally when a published Operation is deleted, it should only ever be a soft delete.

## Add or Edit Operation

This page allows the user to search for an existing model to build an Operation for.  It should have the following controls: 
- "Select existing model" search textbox 
- a disabled "Continue" button

An Operation will have an image selector to upload the image as well as a text area to briefly describe the Operation. When the user uploads an image, it should be saved in the image repository.  Once an image has been selected, it should be displayed beneath the image selector taking roughly half the content area.  When replacing the image for a Operation, each time the image is replaced before clicking Save/Continue, the page should note all of the uploaded images that are not being used anymore, so that when the user saves the page these files can be removed from the image repository.

On the right side of the selected image there should be a box to contain the steps (child Operations) of this Operation.  If there are no steps yet, the text "Please add some steps" should be displayed within it.  Beneath the steps box, there should be an "Add Step" button.  When the user clicks the "Add Step" button, the Operation Step form should replace the Step list.

When the user clicks the edit icon on an existing step, the Operation Step form should replace the Step list and should be populated with the details of the step.

When the user clicks and drags the reorder icon of an existing step, they can reposition the order of the step in relation to the others.

When the user has completed all steps in the Operation, they may click the "Continue" button and continue to the Device form.

### Operation Step (Child Operation)
See [definition](https://github.com/AweSamNet/Refurbie/wiki/Terminology#operation-step-sub-operation).

The user may write a description (instruction) for a step, add an image to represent the step and may optionally continue to add markers for the step.

The Step may also be linked to a part (e.g. a screw) or a set of parts (e.g. a screw and respective washer).  The part selection area should have 2 sections, an area to list the linked parts, and an Add Part area.  

Each part in the linked Parts section, should display a thumbnail of the part, the part name, an edit icon and a "x" delete icon.  The parts section should only show 3 parts maximum with scrolling enabled. 

The part delete icon should prompt the user that the part will be removed from this step, while clicking the edit icon will open the Part dialog with the part details pre-populated. 

Below the Parts list, there should be a button "Add Part".  Clicking this button should open the Add Part dialog, which will allow the user to search for a part, select a part already linked to this model, or add a new part. 

### Add Part Dialog

The Add Part dialog is broken into three sections: the search filter textbox, the results area and the "Add New Part" section.

By default, the results area should be populated with any parts that are already associated to this device model so that the user can quickly select an existing part.  Once the user starts typing, the results area should be populated with/filtered to parts that match the search text.  Parts already linked to this device model should appear that the top of the results list, while public and private unlinked parts should appear below.  Once the user clicks the "Add" button, the dialog should close and the part should be added to the Operation Step.

If the user is unable to locate a pre-existing part, they may add a new one by clicking the "Add New Part" button.  The Add Part Dialog content should be replaced by an empty Part form.  Once complete, the user may click the "Add" button to close the dialog and have the new part added to the Operation Step's parts.

### Part Form

The Part form should consist of the Name, Part Number and the image selection controls.  If the form is in "Add" mode, the save button should have the text "Add Part".  If the form is in "Edit" mode, the button save should have the text "Save".

Once an image has been selected, the uploaded image will be saved to the image repository. If the image has been changed from a previous one, the form should note all the unused images. On saving or on canceling the part save, all unused images should be removed from the image repository.

### Markers

See [definition](https://github.com/AweSamNet/Refurbie/wiki/Terminology#marker).  

The user can place one or many markers on an image by selecting an existing step and clicking on the image.  In the event that a step is selected, all markers not related to the step will be cleared off the Operation image, and all markers associated to the selected step will be loaded onto the Operation image with the respective size and position.  

Clicking the image will add a resizable circle (a marker), with an "x" icon on the top right, a "transform" or "zoom" icon on the bottom right, and a "drag handle" icon on the top left of the Marker.

The user may move the Marker to another position within the bounds of the Operation image by clicking and dragging a Marker's "drag handle" icon.  Releasing the drag handle sets the new position of the marker.  

A marker may be enlarged or reduced in size by clicking and dragging the transform icon.  Releasing the icon will set the marker's size.

A marker may  be removed by clicking the "x" icon of a marker. 

### Importing Operations into another Operation

It may happen that a user would like to import steps from an existing operation (the Target) into the operation they are editing (Current).  In this case the user will be allowed to search for an existing operation for the same device model and ultimately copy all or some of the steps into the current Operation.  When a target Operation is selected to be imported, the user may then select or unselect any operations and steps that are included in the target Operation, to have them imported into the current Operation or to be ignored.  All child Operations of the target will be imported into the current Operation as a sibling to the target Operation instead of a child.

Example: 

| Current | Import Targets | Result |
| ------- | ------- | ------ |
| Remove Motherboard | **Remove HDD** [✔️]<br> - Remove Case [✔️] <br>&nbsp;&nbsp;&nbsp;&nbsp;- Remove screws<br>&nbsp;&nbsp;&nbsp;&nbsp;- Pop off case<br> - Remove HDD screws [✔️]<br> - Pull out hard drive [✔️]<br><br>**Remove RAM** [✔️]<br> - Remove Case [ ]<br>&nbsp;&nbsp;&nbsp;&nbsp;- Remove screws<br>&nbsp;&nbsp;&nbsp;&nbsp;- Pop off case<br> - Pull tab [✔️]<br> - Pull out RAM [✔️]<br>| Remove Motherboard<br> - **Remove Case**<br>&nbsp;&nbsp;&nbsp;&nbsp;- Remove screws<br>&nbsp;&nbsp;&nbsp;&nbsp;- Pop off case<br> - **Remove HDD**<br>&nbsp;&nbsp;&nbsp;&nbsp;- Remove HDD screws<br>&nbsp;&nbsp;&nbsp;&nbsp;- Pull out hard drive<br> - **Remove RAM**<br>&nbsp;&nbsp;&nbsp;&nbsp;- Pull tab<br>&nbsp;&nbsp;&nbsp;&nbsp;- Pull out RAM|

It's important to note that once operations have been imported, they become a snapshot of the original Operations.  For this reason and for the purposes of MVP, the imported operations should retain a list of usernames of all the contributors who had a hand in editing the operation.

## Operation Viewer

A new page is needed to be able to view Operations publicly.

### Search for an Operation

A visitor to the site (authenticated or not) may search for an existing operation by entering any of the following fields:

- Manufacturer
- Model number
- Device Name
- Operation text (partial)

The Operation filter field should be disabled until either the Model number or the Device name is not empty.  If disabled, the Operation filter should have a tooltip that reads "First enter either a Model number or a Device Name".

Below the search fields should be the results area.  By default this area should be empty.  If no results are found, the text "No operations found." should be displayed in the results area.

Once any of the above fields have been modified, the results area should be refreshed with matching results. Upon selecting an Operation, the Operation viewer should be loaded with the selected operation.

### Viewing an Operation

The operation viewer should show the selected operation image on the left of the page.  On the right side of the page should be a list of sub Operations (steps) to be performed.  The user may select the current step to work on by clicking on it.  

When a step is selected (either by default or by the user), the image linked to the step (if any) should be loaded into the left side image.   If the currently selected step does not have an image linked to it, then the image on the left side of the page should be the image from the direct parent of the selected step. 

If the selected step is actually a sub-Operation with child steps, then the node should expand to reveal indented steps of the sub-Operation.  The same image rules apply to selected steps of a sub-Operation.

If a selected step has markers linked to it, these markers should be drawn on top of the left-side image. When a step is unselected and another step selected, then previous markers should be removed and any markers associated to the new step should be drawn on the image.

If a step has a part associated to it, the part should be displayed on the step node as a thumbnail.  Hovering over the thumbnail should display the part information and a larger version of the part image.

# Contacts
See [definition](https://github.com/AweSamNet/Refurbie/wiki/Terminology#contact).

A new page is required to manage a users Contacts.  This page will show a list of all Contacts that this user has created with limited information.  At the top of the page, there should be a "Add Contact" button which opens the "Add Contact" form.  

Each item should have a vertical ellipsis which when clicked displays the following options:
- an "Edit" option
- a "Delete" option

Clicking the Edit option will load the Contact into and show the Edit Contact form.
Clicking the Delete option will prompt the user to confirm and if confirmed, soft-delete the Contact.

## Contact Dialog

The Contact dialog will be divided into three sections: the search filter textbox, the results area and the "Add New Contact" section.

By default, the results area should be populated with any contacts that are already associated to user account so that the user can quickly select an existing user.  Once the user starts typing, the results area should be populated with/filtered to contacts that match the search text.  Once the user clicks the Contact, the dialog should close and the contact should be returned to the caller.

If the user is unable to locate a pre-existing Contact, they may add a new one by clicking the "Add New Contact" button.  The Contact Dialog content should be replaced by an empty Contact Form.  Once complete, the user may click the "Add" button to close the dialog and have the new contact returned to the caller.

## Add or Edit Contact Form

The user may Add or Edit a Contact with the following fields:
- First Name
- Last Name
- Address Line 1
- Address Line 2
- Address Line 3
- City
- Postal Code/Zip Code
- Country
- Home Phone
- Mobile Phone
- Work Phone
- Email Address (comma separated)
- Verified (checkbox) 
- Notes

Clicking the Save or Cancel button returns the user to the calling page.




