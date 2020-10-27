From the requirement and discussions about the overall architectue of the application lets extract specifications around entities, functionality, user interface etc.

# Register
Allow an individual to register as a user
## with credentials
User provides details
* Name
* Mobile number
* Email (optional)
* password (and confirm password)

If the data is unique (this user doesn't exist) and the password is string (enough) the user record will be created

## with google
## with facebook

# Login
Provide a means for a user to log in :
## with credentials
The user navigates to the login page
Provide user name and password
If the user name and password are valid the login is successful
## with google
## with facebook

# Create a Booking
The user logs in
navigate to the booking page
 Is there someway we can show court availability?
 Or shall we just have a dropdown of available courts? 
 This would mean user selecting date and time first.

i.e. 
1. Chose date, Time,
2. Select from list of available courts => 
   need a service method getAvailableCourts(Date requestedTime)
   returns a list of courts, this can be used to build a dropdown on booking form
 
1. select date
   The courts usage day starts at 7:00am and runs to 10:00pm
2. select a time slot
   the day should be broken up in 30 min time slots.
3. select court

We could show a dropdown of available courts≈

If the time slot on the chosen date is available the bookimg is recorded

We need to be able to enter names of people playing. 2-4. 
Need to be able to book on behalf of children. Enter child's name and note that parent is supervisor.

At present people can only book for a week into the future this may change so a booking period needs to be configurable, only allowing people to book a certain number of days into the future.

# View Booking
navigate to view booking page
A list of bookings for the user is displayed
The user may cancel any future bookings
The user may choose to amend any future booking (date/ time slot etc)


# Administration bookings
An administrator needs to be able to block book courts. 
The purpose for which the courts are booked needs to be visible also peoples names need to be put against the block booking
eg. Social tennis occurs each Saturday at 12-2, all courts are used. Member's can add their names to the list for social tennis the number allowed for social should be configurable, during Covid there is a restriction, during normal times this number will be higher to a maximum.

Type of events,
Social Tennis Adult, Children
League Matches
Club Competitions
Maintenance




Entities
## The club
* Name
* Address (1-5)
* email address
* Contact number
* Courts (1..n)
* Bookings (1..n)

## Court
* Number
* Type, grass or all-weather.

## Booking
* Start
* Finish
* Date
* singles/ doubles
* name of people playing

## User
* Name
* password
* Email Address
* Contact Number
* Member Number




