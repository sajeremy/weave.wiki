# Technologies and Technical Challenges
Weave is is a MERN fullstack web app built for users to plan their trips. Users can search for points of interest from an autocompleting search bar and organize activities in their itinerary by day. Key technologies in this webapp are Google Maps API to show points of interest on an interactive map, Google Places Autocomplete to return text-based geographic predictions and business information, and NodeMailer to send email invites to trip participants to view the itinerary.

#### Key Technologies
- API: Google Maps
- API: Google Places AutoComplete
- Module: Nodemailer

### **Backend: MongoDB/Express**
The weave backend was built on MongoDB with user auth, trips, and places stored in a non-relational database. Weave requires a registered user, who can create trips, and add places on a schema built out as Mongoose models with data in the form of document-structures. Express was used to route HTTP requests and configure Middleware in order to be able to fetch trip and place information to be displayed in the frontend.
<br>

Technical Challenges:
- Error handling to check if invited emails were registered as users.
- Structuring schemas to properly save information from the frontend.
- Creating custom routes for inviting trip members.
- Minimizing the number of requests made to the backend / API. 

### **Frontend: React/Redux/Javascript**
Weave is presented interactively where users can update their itineraries and map live based on search inputs. Users can select a recommended POI from the search bar and the map will render markers, numbered in the order of the activity date. Each marker will have an infowindow to display business information including photo, address, rating, hours, and website. These details are also rendered on the itinerary. 


Technical Challenges:
- Using redux to rerender components as they were updated live.
- Fetching information on POI's from Google Places based on User Input.
- Developing a clean, minimalistic style for the web app.
- Managing view space for both the map and the itinerary.



   