Refurbie at its core is a simple inventory and project management system, designed to track and facilitate refurbishing devices for reuse.  

### Inventory Management: Device and parts
Devices can be entered into the system and subsequently set to a certain customizable status related to turn-around readiness.  Each device should be categorized by Brand and Model or Custom (for assembled systems).  For legal purposes, device entry requires a serial number.  This is for historical purposes.  In the event that a device was not legally obtained without prior knowledge of the user, and said device was then stocked or distributed by the user: should the transaction be traced back to the user or Refurbie, the historical transaction data can then be used to cooperate with authorities.

Parts will be associated to a device model to facilitate future repairs of the same device or devices of the same model.  Parts should be entered by name and part number with the option to associate notes (such as where this part can be purchased from) and an image.

### Device disassembly
Each phase of a device disassembly can be marked with a picture of the device in its current state.  
While in edit mode of a phase step, markers can then be placed on the image to indicate where certain parts are located on this image.  This is meant to help the user keep track of where every piece should be located on reassembly.  When viewing a phase step, all markers related to the currently selected step will be highlighted on the image.  Clicking the marker will display an overlay of the marker if it is related to a part.  The overlay will contain the part image (if available) and any details.  Clicking outside the overlay will close the overlay.

**Use Case 1:** A user wants to keep track of screws of varying sizes and their location on the device.  Since small screws can be hard to tell apart, each screw size can be entered as an individual part with respective quantities, and an optional image.  Since it can be difficult to remember where certain sized screws belong on the device, the user may then use customized markers to indicate where on the device's disassembly phase screws of each size belong, by placing a part's respective marker on the associated disassembly phase's image.

### Contacts
A contact represents a person or entity that is associated to a device, either as a point of origin (where the device came from) or as a recipient (where the device is/will be delivered)

**Device**

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| DeviceModelId | ✔️ |
| SerialNumber | ✔️ |
| StatusId (lookup) | ✔️ |
| Notes | |
| ReceivedFrom (Contact Id) | ✔️ |
| DeliveredTo (Contact Id) | |

**DeviceModel**

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| Model # | ✔️ |
| BrandId | |

**Brand**

| Field Name | Required |
| --- | :---: |
| Id| ✔️ |
| Name | ✔️ |

**AssemblyPhase:** A phase composed of a series of steps to reach the next phase

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| DeviceModelId | ✔️ |
| ImageUrl | |
| Description | |

**AssemblyPhaseStep: ** A step containing instructions

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| AssemblyPhaseId | ✔️ |
| Instruction | ✔️ |

**AssemblyPhaseStepMarker:** Markers on a phase image related to a step (and optionally a part)

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| AssemblyPhaseStepId | ✔️ |
| Xpos | ✔️ |
| Ypos | ✔️ |
| PartId | |

**Part**

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| DeviceModelId | ✔️ |
| Name | ✔️ |
| Part Number | |
| ImageUrl | |

**Contact**

| Field Name | Required |
| --- | :---: |
| Id | ✔️ |
| Typical Contact Details | ✔️ |
