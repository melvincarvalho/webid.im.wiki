Each Linked Data Platform container can be a one of a number of types.  The types perform different workflows in regard of where they store the data, either by time window, or specific to connections.

There are currently 4 types.

### simple

This is a simple workflow that by default pulls data from the LDPC and sends data to that LDPC.

### daily

This workflow divides each LDPC into daily sub containers, one per day.  The format of the date is dd-mm-yyyy.  In general data from today's container will be pulled in, and written to.  If no sub container exists, one will be created dynamically, as needed.  

### friends

This workflow divides each LDPC into daily sub containers, one per friend (as delineated by foaf : knows).  The format of the friend is sha256(URI).  


### friendsdaily



