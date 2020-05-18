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
 Is there someway we can show court availability? Or shall we just have a dropdown of available courts? This would mean user selecting date and time first.

I.e. 
1. Chose date Time,
2. Select from list of available coursts => 
need a service method getAvailableCourts(Date requestedTime)
returns a list of courts, this can be used to build a dropdown on booking form
 
select date
select a time slot
select courst

we could show a dropdown of available courts≈

If the time slot on the chosen date is available the bookig is recorded

# View Booking
navigate to view booking page
A list of bookings for the user is displayed
The user may cancel any furure bookings
The user may choose to amend any future booking (date/ time slot etc)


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
* Type

## Booking
* Start
* Finish
* Date
* singles/ doubles

## User
* Name
* password
* Email Address
* Contact Number
* Member Number




