## MVP List
### 1. Project Proposal & GitHub Setup 
### 2. User Authorization
   + **Functionality:** Users can sign in, sign out, sign up, and utilize a demo login to explore app
   + **Backend:** login, logout, signup, demo user, csrf
   + **Frontend:** login, logout, signup, demo user, navbar, styling
### 3. Trips (CRUD)
   + **Functionality:** Users can create a trip with compiled info (dates, times, location, itinerary list)
   + **Backend:**  model, api route (CRUD), validations, seed data
   + **Frontend:** splash page, trip index page, trip show page, create Trip Form, update Trip Form
### 4. Google Maps API
   + **Functionality:** Users will be able to search locations in the app through google maps API
   + **Backend:** auth token, update trip model to connect with location data from Google Maps API, model, api route, validations, seed data
   + **Frontend:** fetch requests, integrate Google Map with show & index pages, style maps and pages
### 5. Google Places Autocomplete API
   + **Functionality:** Users will have recommended POI's based on search inputs and the API will return details on the POI.
   + **Backend:** model, api route, validations for places with appropriate schema to accept POI details.
   + **Frontend:** Update map and itinerary based on selected search results.
### 6. Email invites
   + **Functionality:** Users will be able to invite friends to join their trip via email.
   + **Backend:** Error handling to check if invited emails are associated with a registered user.
   + **Frontend:** Page to accept invites.
### 7. Deploy on Render