# Technical Debt

## Backend
The site uses a ready made custom backend solution which has been manually imported, this means that any changes to behavior outside of already included features necessitates changes to a foreign codebase.

## Database
Seat are stored in a shared table and only contain Rows and Columns as unique data, to minimize the amount of duplicate data. This also means that all calls for a seat number needs to be calculated on the spot each time the number of the seat booked is requested.

## Technical Design Limitations
The site is designed to permit un-registered users complete bookings, according to which the database has also been designed, meaning any redesign which introduces additional limits to non-registered users may stumble on the permissive design philosophy which echoes throughout the entire project.

The site utilizes tailwind, which unlike other existing libraries may necessitate somewhat longer iteration cycles, due to lack of pre-made components.


## Implementation Limitations
The site as of end of development does not utilize ACL or any form of whitelisting/blacklisting, and would need refactoring of some data requests to be adapted for it.

The project does not currently implement any form of GDPR adherence or expiration of data.

## Seat Selection Page
- GenerateBookingID has code not 100% understood and is loaned to some extent