# API
We will need API's for the following :
* add/ edit/ delete/ view (list & single) a court - a court could be as simple and as obbect with  an Id
* add/ edit/ delete a booking - a booking is for a single court, date, time slot, name, email
* view booking (list & single) - with search criteria : by court, by date, by name, by email, by time slot

provide entities for court, booking

# UI
* screen for each API mentioned above
* main screen maybe is an editable calendar that has events(bookings) 

# Server
* provide entity classes for court, booking
* provide controller(s) for the API
* some simple validations : slot is available, the people booked are't already on an overlapping booking

# Database
Choose a database provider (free, appropriate for our needs)
design the schema