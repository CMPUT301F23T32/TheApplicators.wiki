To document initial object-oriented analysis using CRC cards, focusing on the most important anticipated classes, their responsibilities, and collaborators.


Classes: 
* Owner - Nandini
* Tags - Nandini

* Item - Marzia
* ItemsList -Marzia

* Photograph - Jaskeerat
* Scanner - Jaskeerat



| Class: Owner  ||
| ------------- | ------------- |
|Responsibilities | Collaborators|
| Contains all user details - username, list of items and list of tags| Item |
|      | ItemsList |
|      | Tag           |
|      | TagsList  |
|      | Scanner       |
<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-eeba5659-7fff-bec0-6b6d-8836cec85681">

Class: Item |  
-- | --
Responsibility | Collaborators
Add an item with date, brief description, make, model, serial number, estimated value, and comment | ItemDatabase
Edit the details of the item | Owner
Delete an item | Photographs
  | Scanner
  | Tags
  | 

</div>
<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-fcba6faf-7fff-9390-dd69-8bab72cbc72c">

Class: ItemDatabase |  
-- | --
Responsibility | Collaborators
Maintain records of all the items with its details | Item
  | Owner
  |  

</div>
| Class: Tag ||
|------------|--|
|Responsibilities | Collaborators|
|Contains the description of the tag| Item |
|Connects tags and items by allowing user to label item(s) using tags |Owner|

| Class: TagsList | |
|-------------------|--|
|Responsibilities | Collaborators|
|Contains all the tags created| Tag |
|Allows sorting and filtering items by tags| Item |
|| ItemsList |
||Owner|

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-2d79b55a-7fff-801b-a133-e39907101d8b"><div dir="ltr" style="margin-left:-0.75pt;" align="left">

TakePhoto
--
Responsibilities | Collaborators
Take photo from camera | PhotographsScanner

</div></b>