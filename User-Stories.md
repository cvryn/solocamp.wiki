# User Stories

## Users

### Sign Up
**As an unregistered and unauthorized user, I want to be able to sign up for the platform via a sign-up form.**

- As an unregistered user on the `/signup` page:
  - I want to be able to enter my email, username, stage name, profile image, and preferred password on a clearly laid out form.
  - I want the platform to log me in upon successful completion of the sign-up form.
  - So that I can seamlessly access the platform's functionality.

- As an unregistered user entering invalid data on the sign-up form:
  - I want the platform to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill forms I entered valid data into.

### Log In
**As a registered and unauthorized user, I want to be able to log in to the platform via a log-in form.**

- As a registered user on the `/login` page:
  - I want to be able to enter my email and password on a clearly laid out form.
  - I want the platform to log me in upon successful completion of the log-in form.
  - So that I can seamlessly access the platform's functionality.

- As a registered user entering invalid data on the log-in form:
  - I want the platform to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill forms I entered valid data into.

### Log Out
**As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.**

- As a logged-in user on any page of the platform:
  - I want to log out of my account and be redirected to the homepage.
  - So that I can easily log out to keep my information secure.

## Album Management

### Create Album Listing
**As an artist, I want to create a listing for my album so that I can sell my music to other users.**

- As an artist on the `/albums/new` page:
  - I want to fill out a form to enter details about my album, including title, genre, release date, cover image, and tracks.
  - I want to submit the form to create the album listing.
  - So that my album is available for purchase on the platform.

### Update Album Listing
**As an artist, I want to update my album listing so that I can ensure the information is current and accurate.**

- As an artist on the `/albums/:id/edit` page:
  - I want to edit details about my album, including title, genre, release date, cover image, and tracks.
  - I want to submit the form to save the changes.
  - So that my album listing reflects the most accurate information.

### Delete Album Listing
**As an artist, I want to delete my album listing so that I can remove it from the platform if needed.**

- As an artist on the `/albums/:id` page:
  - I want to click a "Delete" button to remove my album listing.
  - I want to confirm the deletion to permanently remove the album.
  - So that my album is no longer available for purchase on the platform.

## Purchasing

### Purchase Albums
**As a user, I want to purchase albums uploaded by other users so that I can enjoy their music.**

- As a user on the `/albums` page:
  - I want to view a list of available albums with their details and prices.
  - I want to click on an album to view more details and purchase options.
  - I want to add the album to my cart and proceed to checkout.
  - So that I can complete the purchase and download the music.

### Add to Cart
**As a user, I want to add albums to my cart so that I can purchase multiple albums in a single transaction.**

- As a user on an album's detail page:
  - I want to click an "Add to Cart" button to include the album in my cart.
  - I want to view my cart to see all added albums and their total price.
  - So that I can purchase several albums at once.

## Wishlist

### Add to Wishlist
**As a user, I want to add my favorite albums to a wishlist so that I can easily find and purchase them later.**

- As a user on an album's detail page:
  - I want to click an "Add to Wishlist" button to save the album to my wishlist.
  - I want to view my wishlist to see all added albums.
  - So that I can keep track of albums I want to purchase in the future.

### View Wishlist
**As a user, I want to view the albums in my wishlist on my profile page so that I can manage my desired purchases.**

- As a user on my profile page:
  - I want to click on a "Wishlist" tab to view all albums I have added to my wishlist.
  - I want to see the album details and purchase options.
  - So that I can decide which albums to buy next.

### Remove from Wishlist
**As a user, I want to remove albums from my wishlist so that I can update my list of desired albums.**

- As a user on my wishlist page:
  - I want to click a "Remove" button next to any album to delete it from my wishlist.
  - I want to confirm the removal to update my wishlist.
  - So that my wishlist only contains albums I still want to purchase.

### View Other Users' Wishlists
**As a user, I want to view the wishlists of other users so that I can discover new music based on their preferences.**

- As a user on another user's profile page:
  - I want to click on a "Wishlist" tab to view all albums they have added to their wishlist.
  - I want to see the album details and purchase options.
  - So that I can explore new music recommended by other users.

## Reviews

### Leave Review
**As a user, I want to leave a review on albums that I have purchased so that I can share my opinion and help others make informed decisions.**

- As a user on the `/albums/:id` page:
  - I want to click a "Leave Review" button to write a review for the album.
  - I want to submit my review with a rating and comments.
  - So that my feedback is visible to other users.

### Update Review
**As a user, I want to update my existing reviews so that I can correct or change my feedback based on new experiences.**

- As a user on the `/reviews/:id/edit` page:
  - I want to edit the rating and comments of my review.
  - I want to submit the form to save the changes.
  - So that my review accurately reflects my current opinion.

### Delete Review
**As a user, I want to delete my reviews so that I can remove my feedback if it is no longer relevant.**

- As a user on the `/reviews/:id` page:
  - I want to click a "Delete" button to remove my review.
  - I want to confirm the deletion to permanently remove the review.
  - So that my feedback is no longer visible on the platform.