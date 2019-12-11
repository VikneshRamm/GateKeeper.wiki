Tables Required for this application and columns in each table

## GatePass Details
* Primary Key
* Gate Pass Number
* Customer Company
* Customer Name (Person who raised the gate pass)
* Customer Name (Person who actually sends the board)
* Gate Pass Issue Date
* Customer Team Name
* Returnable / Not Returnable
* Return Date
* Soliton Contact Person (as per Gate Pass)
* Contact Person Phone Number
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
* Shipment From
* Shipment To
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
* User Access Level (5, 10, 15)

## Customer
* PK
* Customer Name
* Customer Company
* Customer Location
