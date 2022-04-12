## Overview

* The landing page will feature local businesses offering their services
* All users (logged in or logged out) will be able to browse businesses 
* Only logged in users will be able to book services, leave reviews, and "favorite" businesses 

## Sign In / Create an Account

* Landing page will show two links: "Sign In" and "Create an Account"
* Upon clicking the "Sign In" link, a modal will show with the option to sign in or create an account 
    * The sign in form will ask for a valid email and password
    * Error messages will render if user inputs blank field and / or inputted credentials are incorrect
* Upon clicking the "Create an Account" link, a modal will show, with the option to create an account or sign in. The sign up form will ask users to provide the following: 
    * First and last name (error message will render if fields are empty)
    * Email address (error messages will render if fields are empty or email is invalid)
    * Phone (error messages will render if fields are empty or phone is invalid)
    * Optional image URL (error message will render if URL is invalid)
    * Password (error message will render if password is not at least 6 characters long)
    * Confirm Password (error message will render if this field does not match the 'Password' field
    * Checkbox indicating whether or not the user is a business owner and wants to list their business
    * Once a user successfully creates an account, they will be signed in and redirected to the home page 
* Once signed in, users will see:
    * A profile button in the top right corner with an option to sign out
    * A navigation bar on the top that can be used to navigate through the following:
        * Bookings
        * Reviews
        * Favorites
        * My Business (only business owners will see this)

## Demo User
If users do not have an account and do not want to create an account, they can log in as a demo user to explore the site's functionality 

* A demo user login button is available on both the sign up and sign in pages

## Businesses

* Business owners will see a "List Business" link on the home page. Upon clicking this link, a form will render with the following fields:
    * Name of business (error message will render if field is empty)
    * Address of business (error message will render if field is empty)
    * Description of business (error message will render if field is empty)
    * Phone (error message will render if field is empty or non-integers present)
    * Website (optional: error message will render if field is empty or website is invalid)
    * Capacity (starting from 1 - how many customers they can service per hour)
* Once completed, business owners can view their listing. Only business owners will see an "Edit" link on their listing page. Upon clicking the "Edit" link, business owners will have the option to edit or delete their listing

## Services

* Upon completing their business listing, business owners will see a "Next" button on the page, which will bring them to the next page 
* The next page will contain a list of checkboxes for services offered and adjacent input field for prices (error message will render if form submitted without at least one box checked):
    * Women's Haircuts
    * Hair Coloring 
    * Makeup
    * Hair Styling  
    * Men's Haircuts
    * Nails
    * Waxing
    * Spa
* On the business listing's page, next to "Services", only business owners will be able to see an "Edit" link, which will allow them to edit or delete their services 

## Languages

* Upon filling out what services their business offers, business owners will see a "Next" button on the page, which will bring them to the next page 
* The next page will contain a list of languages with checkboxes
* On the business listing's page, next to "Languages", only business owners will be able to see an "Edit" link, which will allow them to edit which languages they speak

## Bookings

* On each business's page, there will be a calendar of availability
* Customers can select open time slots and book appointments
* Once an appointment has been made, customers can navigate to their "Appointments" navigation link, where they will be able to edit or delete appointments 

## Reviews

* On each business's page, there will be a "Reviews" section at the bottom
* If customers have previously booked with the business, then they will be able to leave a review
* Once a customer leaves a review, they will see their review rendered on the page along with an "Edit" button next to it, allowing them to edit or delete the review 

## Favorites

* On each business's page, there will be a heart symbol at a top (outlined in red but filled with white)
* When customers click on the heart symbol, the symbol will fill in with a red color, and that business will show up in their "Favorites" tab 
* To un-favorite a business, customers can go to their "Favorites" tab and click "Remove", or they can go to the business' page and click on the heart symbol, which will render from red-filled to white-filled