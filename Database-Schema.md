Tables Required for this application and columns in each table

## GatePass Details
* Primary Key
* Gate Pass Number
* Customer Name (Person who raised the gate pass)
* Customer Name (Person who actually sends the board)
* Gate Pass Issue Date
* Returnable / Not Returnable
* Return Date
* Soliton Contact Person (as per Gate Pass)
* Comments (300 words max)
* Gate Pass Scanned or Photocopy

## Device Details
* Primary Key
* UID
* GatePass Number
* Device Name
* Description
* Device Status

## Shipment Details
* Primary Key
* Device UID Array
* Shipment From (Location)
* Shipment To (Location)
* Person Initiating Shipment (PK from user table)
* Person Receiving Shipment (PK from customer table)
* Shipping Ninja Responsible (Shipping Ninja PK)
* Shipment Delivery Date (Worst case date by which it has to be returned)
* Shipment Mode
* Shipment Status
* Comments

## Shipment Status
* PK
* Shipment Status

## Shipment Mode
* PK
* Shipment Mode

## Users 
* PK
* User Name 
* User Short Name
* User Contact Number
* User Alternate Contact Number
* User Soliton Email ID
* User Access Level (5, 10, 15)

## Customer
* PK
* Customer Name
* Customer Company ID
* Customer Phone Number
* Customer Email ID
* Customer Team Name

## Location Details
* PK
* Location Name
* Location ID (Soliton, Customer, Ext Vendor etc.)
* Address
* Contact Number
* City
* State
* Country

## Location Type
* PK
* Location Type


## Questions
1. City, State, Country - Should they be handled in front end or in the database? Should we save all this information in the database as separate ids or just save the text? Should we create separate tables for them?