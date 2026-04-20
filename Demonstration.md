 Demonstration Draft #

## Steps to reproduce in the phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration. Within this time frame,one or more selected students 
must complete the following steps: 

1. Clone the group repo to a new folder.
2. Checkout the phase 2 tag (`0.2.*` tag).
3. Use gradle at command line, to clean and build the project.
4. Use gradle at command line, to clean and build the project again.
5. At command line, launch HTTP Server with Postgres implementation 
6. With HTTP Rest Client or Postman, do the following actions through the API:
   1. Create two users
   2. Try to create another user with the same email of the first 
   3. Create three locations - Portugal -> Lisboa -> Oeiras -> Paço de Arcos 
   4. List child locations of Lisboa
   4. Add three Houses to Paço de Arcos
   5. List all Houses
   6. Show the details of one of the houses
   7. Create two bookings for the firts house with the first user 
   8. Try to create a booking with an invalid date format and another that overlaps the first created  
   9. List all bookings of the first house 
   11. Show the details of one booking
   12. List all house using a page of length 2, going through all the pages.
   13. Remove a booking
   14. Try to show the details of the previous booking
7. Launch the browser
8. Go to the application root and follow all edges of the navigation graph

**Note** - In order to optimize time during the presentation, it is recommended to prepare a file containing all the necessary HTTP requests for point 6, or alternatively, a Postman collection.