# Use Case details

### 1. Use Case Name: Book a Seat
**Actor:** User <br/>
**Scenario:** 
1. User has to search for trips using Origin, Destination, and Date.
1. User will select a specific trip and required seats.
1. After seat selection, the user will insert passenger information, stoppage, apply a coupon(if have), and with confirmation, the user will pay the fare using an online payment gateway. 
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
1. Enter Name, Mobile number, Email and Password.
1. Submit 

**Exception:**
1. Mobile/Email already exists. 
1. Invalid email address.
1. The password should be a minimum of 6 digits which contain a minimum of 1 capital letter, 1 smaller letter, 1 number, and 1 special character. 
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs a unique mobile number/email
1. Must have a proper internet connection


**Post condition:**
1. Successful: Registration is successful and redirected to the home page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 



### 6. Use Case Name: User Login to the Application
**Actor:** User <br/>
**Scenario:** 
1. Enter Mobile Number/Email and password
1. Submit 

**Exception:**
1. Invalid Mobile/Email or Password. 
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs an existing active account 
1. Must have a proper internet connection


**Post condition:**
1. Successful: Login is successful and redirected to the home page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 


### 6. Use Case Name: Reset Password
**Actor:** User <br/>
**Scenario:** 
1. Enter Mobile Number/Email
1. Submit 
1. Reset password OTP and new password.

**Exception:**
1. Invalid Mobile/Email. 
1. Invalid OTP
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs an existing active account
1. Must have a proper internet connection


**Post condition:**
1. Successful: Password reset successful and redirected to the login page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 


### 7. Use Case Name: Edit Profile
**Actor:** User <br/>
**Scenario:** 
1. Modify Mobile Number/Email/name
1. Submit 

**Exception:**
1. Something went wrong
1. No internet connection
1. Field data can't be empty

**Precondition:**
1. User needs an existing active account and an authorized 
1. Must have a proper internet connection


**Post condition:**
1. Successful: Information is updated and stay on the same page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 



### 8. Use Case Name: Update Password
**Actor:** User <br/>
**Scenario:** 
1. Enter the current password, and new password, and confirm the new password
1. Submit 

**Exception:**
1. Something went wrong
1. No internet connection
1. The password should be a minimum of 6 digits which contain a minimum of 1 capital letter, 1 smaller letter, 1 number, and 1 special character. 

**Precondition:**
1. User needs an existing active account and an authorized 
1. Must have a proper internet connection


**Post condition:**
1. Successful: Information is updated and stay on the same page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 


### 9. Use Case Name: Deposit Credit
**Actor:** User <br/>
**Scenario:** 
1. Enter the amount
1. Submit 
1. Redirect to the payment gateway page. 
1. Pay the amount

**Exception:**
1. Something went wrong
1. No internet connection
1. Deposit Fail

**Precondition:**
1. User needs an existing active account and an authorized 
1. Needs enough balance to deposit. 
1. Must have a proper internet connection


**Post condition:**
1. Successful: Show deposit successful message and redirect to the profile page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 


### 10. Use Case Name: Delete Account
**Actor:** User <br/>
**Scenario:** 
1. Read the terms and conditions clearly
1. Submit Delete account request 

**Exception:**
1. Something went wrong
1. No internet connection

**Precondition:**
1. User needs an existing active account and an authorized 
1. Must have a proper internet connection


**Post condition:**
1. Successful: Log out and redirect to the home page. 
1. Unsuccessful: Stay on the same page and will give an error message.
1. Exception: Stay on the same page and will give an error message. 

