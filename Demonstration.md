 ## Demonstration Draft #

### Steps to reproduce in the Phase 2 demonstration

Each group will have a maximum of 15 minutes for their demonstration. Within this time frame, one or more selected students must complete the following steps:

1. Clone the group repository into a new folder.  
2. Check out the Phase 2 tag (`0.2.*`).  
3. Use Gradle from the command line to clean and build the project.  
4. Use Gradle from the command line to clean and build the project again.  
5. From the command line, launch the HTTP server with the PostgreSQL implementation.  
6. Using HTTP REST client or Postman, perform the following actions through the API:  
   1. Create two users.  
   2. Attempt to create another user with the same email as the first user.  
   3. Create four locations: Portugal → Lisboa → Oeiras → Paço de Arcos.  
   4. List the child locations of Lisboa.  
   5. Add three houses with the location set to Paço de Arcos.  
   6. List all houses.  
   7. Show the details of one house.  
   8. Create two bookings for the first house using the first user.  
   9. Attempt to create a booking with an invalid date format and another that overlaps with an existing booking.  
   10. List all bookings for the first house.  
   11. Show the details of one booking.  
   12. List all houses using pagination with a page size of 2, navigating through all pages.  
   13. Remove a booking.  
   14. Attempt to show the details of the previously removed booking.  
7. Launch the browser.  
8. Navigate to the application root and explore all edges of the navigation graph.  

**Note** – To optimize time during the presentation, it is recommended to prepare a file containing all the necessary HTTP requests for step 6, or alternatively, a Postman collection.