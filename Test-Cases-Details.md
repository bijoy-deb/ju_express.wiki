# Test case details
## Test Case 1: Search available trips
Test Case ID: TC_001<br/>
Test Scenario: Guest user searches for available bus trips based on origin, destination, and date.<br/>
Pre-condition: User has launched the app and is on the trip search page.<br/>
**Steps:**<br/>
1. Select From, To, and date.
1. Click Search button.<br/>

Expected Result: The system should display available trips based on the provided search criteria.<br/>
Post-condition: The available bus trips are shown to the user.<br/>

## Test Case 2: Book a seat
Test Case ID: TC_002<br/>
Test Scenario: Guest user books a bus seat after searching for a trip.<br/>
Pre-condition:  User has successfully searched for a bus trip.<br/>
**Steps:**<br/>
1. Select an available trip.
1. Choose the required seat.
1. Enter contact details (Name, Mobile number, Passenger type, Gender).
1. Select the payment method.
1. Complete the payment process.<br/>

Expected Result: The seat should be booked, and the user should receive the ticket via email/SMS.<br/>
Post-condition: The booking confirmation and ticket are issued to the user.<br/>
## Test Case 2: Download a ticket

##Test Case ID: TC_003<br/>
Test Scenario: Guest user downloads an existing ticket.<br/>
Pre-condition:  Must have an active ticket.<br/>
**Steps:**<br/>
1. Select Download menu.
1. Insert PNR and mobile number.
1. Submit.

Expected Result: If the provided PNR and mobile number are valid give the ticket for download otherwise show an error message.<br/>
Post-condition: User will be able to download the ticket.<br/>

<img width="1435" alt="image" src="https://github.com/user-attachments/assets/7d253206-9734-4e5b-ab9d-45aa3f1d5d6c">
