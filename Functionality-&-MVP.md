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
### 5. User Profiles & Trip Member Invitation
   + **Functionality:** Users will have a profile to view their current and past trips and be able to invite other users to collaborate on a trip
   + **Backend:** model, api route, validations, seed data, update Trips model with group member profiles, update Trip show page with voting/likes, provide access to Trip CRUD only to members
   + **Frontend:** User show page, update Trip show page with voting/likes and member list, splash trip index with voting/likes on other group itineraries  
### 6. Chat
   + **Functionality:** Users will be able to share locations, itineraries, ideas over shared chat
   + **Backend:** model, api route, validations, seed data, update Trip model with chat association
   + **Frontend:** update chat in trip show page 
### 7. Deploy on Render