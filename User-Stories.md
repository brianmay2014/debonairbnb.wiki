# User Stories

## Patrons (user)

### Sign Up

* As an unregistered patron, I want to be able to sign up for the website.
    * I would like to enter  my details (patron name, e-mail address, etc.) in an organized form.
    * I should be logged  into the website immediately after successful sign-up.
  * If my registration information is invalid
    * The form should let me know what was wrong in a clear way, and keep any data that was correct on the form.

### Log in

* As a registered and unauthorized patron, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my credential and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
  * When I fail to log in because of invalid credentials and/or password:
    * I would like the website to inform me of the validations I failed to pass in a secure way.

### Demo User

* As a grader/recruiter I should be able to log in easily via a demo user button to view the site's functionality.

### Log Out

* As a logged in patron, I want to be able to  log out of the website when I am finished with an easy to find button to protect my data and user information.

## Estates (Spots)

### Create Estates

* As a logged in patron
  * I should be able to create a new Estate to rent out to other Patrons with a clearly laid out form
  * When I'm on the new Estate form, I should be able to upload photos of my Estate for other Patrons to view before booking and provide all the relevant details (such as availability, location).

### Viewing Estates

* As a logged in or logged out patron, I want to be able to view a selection of Estates. (todo: which? how?)
  * When I'm on the `/estates` page
    * I should see a selection of estates (possibly organized by type or category)
      * So that I can easily find other estates  to charter.
   * I should be able to search  for estates by location and availability.

* As a logged in _or_ logged out patron, I want to be able to view a specific estate and review its attributes.
    * I can view the location in greater detail, see the description, amenities etc.
    * I can view the availability and  make a booking.

### Updating Estates

* As a hosting patron, I can update the details and availability of my estate whenever I like.
  * I can click edit access a form to make the changes that I need.

### Deleting Estates

* As a hosting patron, if I no longer wish to charter my estate I can delete my listing.
  * When viewing or editing my estate
    * I can click "Delete" to permanently delete a estate
      * with confirmation so that I do not accidentally delete an estate!

## Charters (Bookings)

### Create Bookings

* As a logged in patron viewing an estate, I should be able to charter the estate for blocks of time where it is available.

### Viewing Bookings

* As a logged in or logged out patron, I should be able to see all of my bookings on the `/charters` route.
* As a hosting patron, I should be able to see all of my outstanding and upcoming charters.

### Updating Bookings

* As a patron, I can update the dates of my charter if the estate has availability.  

### Deleting Booking

* As a hosting patron, I can cancel charters when I can no longer host my estate for a future engagement.
* As a patron chartering an estate, I can cancel my charter if I can no longer make it during a particular time period. 
   * I understand that there may be  penalties associated for canceling my charter close to the booking.
