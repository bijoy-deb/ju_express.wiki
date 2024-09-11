# Use Case details

### 1. Use Case Name: Book a Seat
**Actor:** User <br/>
**Scenario:** 
1. User has to search for trips using Origin, Destination, and Date.
1. User will select a specific trip and required seats.
1. After seat selection, the user will insert passenger information and with confirmation then user will pay the fare using online payment gateway. 
1. If payment is successful, the system will provide ticket details and it will send a copy via SMS or Email. 

**Exception:**
1. Name and mobile number missing
1. No departure found
1. Seat [1] has been expired from your selection
1. Something went wrong
1. Payment has been failed
1. No internet connection

**Precondition:**
1. Must have a proper internet connection
1. Need to confirm payment within the specified time. 
1. Available amount on a payment gateway for payment.

**Post condition:**
1. Successful: User can get the ticket and the system will send a copy via SMS or Email. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 

### 2. Use Case Name: Download Ticket
**Actor:** User <br/>
**Scenario:** 
1. User has to search for the ticket using PNR and mobile number.

**Exception:**
1. Invalid PNR or Mobile number
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs a valid PNR and mobile number


**Post condition:**
1. Successful: User can get the ticket to download. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 


### 2. Use Case Name: Download Ticket
**Actor:** User <br/>
**Scenario:** 
1. User has to search for the ticket using PNR and mobile number.

**Exception:**
1. Invalid PNR or Mobile number
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs a valid PNR and mobile number


**Post condition:**
1. Successful: User can get the ticket to download. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 


### 3. Use Case Name: Ticket Cancel Request
**Actor:** User <br/>
**Scenario:** 
1. User has to search for the ticket using PNR and mobile number.
1. Send ticket cancel request.

**Exception:**
1. Invalid PNR or Mobile number
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs a valid PNR and mobile number
2. User can't cancel a ticket after 24 hours of departure. 


**Post condition:**
1. Successful: Request sent to admin for approval. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 



### 4. Use Case Name: Book seat from Popular bus trips
**Actor:** User <br/>
**Scenario:** 
1. User can select a specific route from the home page to book a ticket easily. 
1. After selecting the route rest process is same as "book a seat"

**Exception:**
1. Something went wrong
1. No internet connection
1. Other exceptions same as "Book a seat"

**Precondition:**
1. Must have a proper internet connection
1. Other Preconditions same as "Book a seat"


**Post condition:**
1. Successful: User can get the ticket and the system will send a copy via SMS or Email. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 



### 5. Use Case Name: User Registration to the Application
**Actor:** User <br/>
**Scenario:** 
1. User can select a specific route from the home page to book a ticket easily. 
1. After selecting the route rest process is same as "book a seat"

**Exception:**
1. Something went wrong
1. No internet connection
1. Other exceptions same as "Book a seat"

**Precondition:**
1. Must have a proper internet connection
1. Other Preconditions same as "Book a seat"


**Post condition:**
1. Successful: User can get the ticket and the system will send a copy via SMS or Email. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 

