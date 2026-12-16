# codebasics-adf-staynest

The pipeline copies file(hotels.csv) from raw to bronze folder and get metadata
gives output of child items which is the list of files/folder inside raw folder.

LINKED SERVICE- establishes the connection between Azure Data Factory and your storage account/container (staynest)

DATASETS-
has 2 activities -
1)copy_data
Reads hotels.csv from the raw folder.
Copies the file into the bronze folder.
2)Get Metadata
Examines the raw folder.
Returns its child items.
- Returned bookings.csv, customers.csv and hotels.csv.

DEBUG/TEST/TRIGGER -to run it click on debug or you can also add trigger and it will run