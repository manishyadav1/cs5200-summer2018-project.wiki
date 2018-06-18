# 1. Problem Statement
Users wants to travel world but they are not able to find a suitable website where they can manage their travel plan at one single place. They have to switch between various websites for searching tourist attraction places, hotels, making itineraries etc. We want to accommodate all their requirements at one single website.

# 2. Proposed Statement
We will create a website which will primarily cater to making travel plans. User would be able to make their own personal travel plans and can also search for various packages provided by various travel agents and could sign up for the trip. The current scope would be creating and planning a vacation tour. We would also like to extend it to adding hotel and airline bookings. User would be able to search for various hotels and flights and would be able to add it to their itinerary. Booking of hotel and airline would done by user and we will not support it. We will search for the hotels and flights and  will cache the result to our DB to add the requested item to their travel plans.

# 3. Three potential domain objects
* Itinerary: An itinerary would contain location (which is another domain object), images, and various other details of the travel plan. Both normal user and travel agents would be able to create the itinerary. Normal user itinerary would expire after the travelled date but the agent’s itinerary would keep repeating periodically.

* Location: Location will have Country, State and City and would be populated using API as and when needed. We would not populate the data of all the countries and cities. As user would create itinerary of the cities, they would be cached in the database.

* Reviews: Those users who have went out on an adventure with an agent by choosing a specific itinerary they would be able to review and comment on the itinerary and would be able to give star rating to the travel plan/ itinerary.

# 4. Three potential human users:

* Registered User: Registered user would be able to create travel plans, enroll for travel plans created by travel agents.

* Travel agents: Travel agents would be able to create itinerary/travel plans and would be able to enroll the normal registered users.

* We would be using 3 APIs so we would have only 2 users

# 5. Goals the user could accomplish
The user can accomplish creating his own travel plans and organize the entire itinerary by choosing the locations to visit. The travel organization can publish their itineraries so that they can lure customers to sign-up for it and organize the users travel who don’t want to travel or organize their own plan. The third gaol is the user can follow other users and keep track of their travel plans and can also follow organizations to keep track of new travel itineraries. Users can also post reviews once they complete their travel and shared their experience to encourage and benefit  others.

# 6. Relations with other users
Signed up users can follow each other and keep track of their travel plans. Users can follow travel organizations to keep track of new itineraries to sign up for. Travel organizations can track which all users have joined which itineraries. And can also review the reviews by those users for improvement

# 7. Relations with domain objects
* Each signed user can sign up for the intermarries and the second relation is that each user can post multiple reviews. 
* Each travel organisation can create multiple itineraries and  the second relation is that each user can view reviews.

# 8. Relations with other domain objects
* Each itinerary has a review and each review belongs to an itinerary. 
* Each itinerary has a location and each location has an itinerary.

# 9. API Consumed information
The api we will be using for searching locations around the world based on user input is:
http://tour-pedia.org/api/
This api is a service that returns information about Places - defined within this API as accommodations, restaurants, attractions or points of interest - and related Reviews using RESTful requests.
This below query allows you to query for place information on a variety of categories, such as: accommodations, attractions, restaurants and point of interest. Currently you can search for places from 8 locations: Amsterdam, Barcelona, Berlin, Dubai, London, Paris, Rome and Tuscany. A Places search returns a list of Places along with summary information about each Place.
A Places search request is an HTTP URL of the following form: 
http://tour-pedia.org/api/getPlaces?parameters
Parameters
* location - The location of the places. Currently we have 8 possible locations: Amsterdam, Barcelona, Berlin, Dubai, London, Paris, Rome, Tuscany.
* category - Defines the type of the places such as accommodation, attraction, restaurant, poi (point of interest)
* name - The text string on which to search among the names of all the places, for example: "Hotel Bologna"
* source - Search the places recovered by only a source. A source can be: Booking, Facebook, Foursquare, Google Places. 
At least one parameter among location, category and name must to be defined.
Further documentation can be found [here](http://tour-pedia.org/about/datasets.html). 

REF: http://tour-pedia.org/about/index.html

We will also be using this [API](https://developers.google.com/maps/documentation/geocoding/intro) for location and address finding in order to build itinerary.
