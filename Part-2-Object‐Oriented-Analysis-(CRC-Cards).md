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

| Class: Tag ||
|------------|--|
|Responsibilities | Collaborators|
|Contains the description of the tag| TagsList |

| Class: TagsList | |
|-------------------|--|
|Responsibilities | Collaborators|
|Contains all the tags created| Tag |
|Connects tags and items by allowing user to label item(s) using tags | Item |
|Allows sorting and filtering items by tags| ItemsList |

