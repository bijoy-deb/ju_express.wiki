# Software Requirments Specification for JU EXPRESS - Bus Ticket Booking Application

Prepared by:<br />
**Bijoy Chandra Debnath**<br />
**ID: CSE202301140**<br />
**Batch: 31st**<br />

Submitted to:<br />
**Dr. Md. Musfique Anwar**<br />
**Associate Professor**<br />
**Dept. of CSE**<br />
**Jahangirnagar University**<br />

### Version 1.0

# Chapter 1: Introduction
## 1.1 Purpose

The goal of this Software Requirements Specification (SRS) is to define the require- ments for the JU EXPRESS - BUS TICKET BOOKING APPLICATION. This docu- ment details the functional and non-functional requirements, constraints, and other key considerations for its development. It serves as a comprehensive guide for developers, stakeholders, and quality assurance teams, outlining the platform’s features and func- tionalities. <br />
The platform is designed to offer users a seamless and efficient way to book bus tick- ets, manage their profiles, and access related services. This SRS aims to provide all stakeholders with a clear understanding of the project’s goals and scope, supporting the successful development and implementation of the platform.<br />

## 1.2 Intended Audience and Reading Suggestions

This SRS is for developers, project managers, users, and testers. Further, the discussion will provide all the internal, external, functional, and also non-functional information about ”JU EXPRESS - BUS TICKET BOOKING APPLICATION”.<br />

## 1.3 Project Scope

The scope of this project includes the development of a mobile application for a bus booking ticket system.
This application will offer a user-friendly interface for customers to search for bus trips, book tickets, manage their booking, and perform other related tasks. This app is in- tended to serve as a bridge between a bus operator and passengers, offering a reliable and efficient means to plan and book bus trips.<br />

**Benefits of this mobile application:**<br />

1. Passengers can book tickets with instant online payment.<br />
2. Passengers can book tickets with due. The amount they will pay while getting on the bus.<br />
3. Passenger can book tickets using credits from their account.<br />
4. Passengers can download tickets<br />
5. Passengers can log in to manage their booking history, credit account, credit de- posit using payment method and statement.<br />
6. Passengers can send ticket cancellation requests.<br />
7. To easily search passengers can choose trips from popular bus trips<br /><br />

**Objectives of this application are to:**<br />

1. Create a user-friendly mobile application that allows passengers to search, book, and manage tickets hassle-free.<br />
2. Provide a comprehensive set of features to handle from creating profiles to booking, canceling, and downloading tickets.<br />

**Goals of this application are to:**<br />

1. Book tickets easily using a mobile rather than standing in a long station queue.<br />
2. Ensure smooth process.<br />
3. Payment is received securely from the payment gateway.<br />

## 1.4 Risk

1. Due to unstable connectivity between the payment gateway and application, pas- sengers might not get a ticket even after paying.<br />
2. An Insecure payment process might expose passengers to fraud or theft.<br />
3. Error in confirming ticket might lose passengers.<br />


# Chapter 2: Overall Description
## 2.1 Product Perspective
”JU EXPRESS - BUS TICKET BOOKING APPLICATION” is a cloud-based mobile application where passengers can book tickets easily by paying using a payment gateway. It will reduce time, and hassle than manual ticket booking from the counter. For easy management, passengers will get profile management where they can use credit accounts, due ticket issues and request to cancel a ticket.<br />

## 2.2 User Classes and Characteristics
”JU EXPRESS - BUS TICKET BOOKING APPLICATION” has 2 types of users. • Guest User<br />
• Registered User<br />
Guest users will be able to book tickets using instant payment, download tickets, and send a request to cancel tickets with public data.
With the guest user features the registered users will get a user profile where they can manage credit accounts, check booking history, and deposit to credit accounts and statements.<br />

## 2.3 Product Functions<br />

1. Searching for bus trips by origin, destination, and date.<br />
2. Selecting trips and seats.<br />
3. Completing ticket purchases with various payment methods(Instant, Due, Credit). <br />
4. Downloading tickets<br />
5. Requesting ticket cancellations<br />
6. User profile management (signup, sign-in, password reset, profile update)<br />
7. Viewing booking history<br />
8. Managing credit deposits<br />
9. Viewing transaction statements<br />

## 2.4 Operating Environment
Operating environment of JU EXPRESS - BUS TICKET BOOKING APPLICATION is listed below:<br />

• Operating System: Android, iOS<br />
• Database: SQLite<br />
• Programming Language: Dart<br />
• Framework: Flutter<br />

## 2.5 Constraints
• The app should be designed for both iOS and Android platforms. <br />
• The app must ensure a smooth user experience with minimal downtime.<br />
• The app must comply with applicable data protection laws and payment security standards.<br />
• This app should be run on a standard amount of devices.<br />
• This app has to be developed within 1 month.<br />

## 2.6 Assumptions and Dependencies
• Users will have a stable internet connection to use the app.<br />
• Users are familiar with mobile browsing and can interact with applications.<br />

# Chapter 3: System Features
## 3.1 Functional Requirements

**1. As a guest user**<br />
     I want to search for the trip<br />
     **so that**, I can book seats. <br />
     **Confirmation**<br />
      **•** To search trips, users must specify the Origin, Destination, and Date.<br />
      **•** User will get available trips based on the searched route.<br />
      **•** After choosing one trip, the user will select the required seats.<br />
      **•** User has to insert contact details(Name, Mobile number, Passenger type, etc.), select boarding and dropping points.<br />
      **•** After confirming the information, the user will get the option to select a payment gateway. Meantime, the seats will be reserved temporarily.<br />
      **•** By selecting a payment gateway the user will pay the fare. Users can issue a ticket using the Pay Later option. Mainly they will pay the amount on the bus. Also, using a credit account they can issue tickets as well.<br />
      **•** After payment, the user will get the ticket. They will get it via mail/SMS as well.<br />


**2. As a guest user**<br />
     I want to download the tickets<br />
     **so that,** I can get a copy of the tickets.<br />
     **Confirmation**<br />
       **•** In case, the user loses the ticket, they can re-download the ticket using PNR and mobile number.<br />

**3. As a guest user** <br />
     I want to send a cancellation request for the tickets<br />
     **so that,** I can cancel my ticket.<br />
     **Confirmation**<br />
       **•** Using PNR and mobile users can send ticket cancellation requests. If it’s eligible to cancel, then it will send a request to the admin panel.<br />

**4. As a guest user**<br />
     I want to get a popular bus trips<br />
     **so that,** I can book tickets quickly.<br />
     **Confirmation**<br />
       **•** User can search trips from popular bus trips. It will redirect to the trip list.<br />

**5. As a new user**
     I want to register by creating a username and password<br />
     **so that,** the system can remember me and my data.
     **Confirmation**<br />
       **•** User will fill up name, mobile number, email, and password.<br />
       **•** After submitting it will go to the OTP page.The user will get the OTP on his mobile or email.<br />
       **•** Once verified the OTP user will be updated as a registered customer.<br />
       **•** If the customer didn’t complete the OTP process. In this case, they have to verify before login. That means the system will keep their data as well.<br />

**6. As a registered user**<br />
     I want to log in with my username and password<br />
    ** so that,** the system can authenticate me and I will be able to access the features that are only for registered users.<br />
    **Confirmation**<br />
      **•** Using username and password users will log in. The username can be a mobile number or email.<br />
      **•** If the customer didn’t complete the OTP process. In this case, they have to verify before login.<br />

**7. As a registered user**<br />
     I want to reset my password<br />
     **so that,** I can retrieve my password.<br />
     **Confirmation**<br />
      **•** The user will get the forget password option on the login page.<br />
      **•** To verify the user, the system will send an OTP to mobile/email. Using the OTP user can set a new password.<br />

**8. As a registered user**<br />
     I want to update my password<br />
     **so that,** I can keep secure my password.<br />
    ** Confirmation**<br />

        **•** The logged-in user will get the update password menu.<br />
        **•** By inserting the current password the user can set a new password.<br />
**9. As a registered user**<br />
     I want to check the booking history<br />
     **so that,** I can see all of the bookings. <br />
     **Confirmation**<br />

       • The logged-in user will get the booking history menu.<br />
       • It will display previous and active bookings for a specific date range.<br />

**10. As a registered user**<br />
      I want deposit to my credit account<br />
      **so that**, I can book tickets using credit.<br />
      **Confirmation**<br />

      • The logged-in user will get the credit deposit menu.<br />
      • The user will insert the amount then, it will redirect to the payment page. If payment is successful then it will be added to the credit account.<br />
      • Show necessary message when payment is failed.<br />

**11. As a registered user**<br />
      I want to check my statement<br />
      **so that,** I can see details of my transactions.<br />
      **Confirmation**<br />

     • The logged-in user will get the statement menu.<br />
     • The user will search transactions for a specific date range.<br />


**3.2 Non-Functional Requirements**<br />
    **1. Performance**<br />
        • The app should respond quickly to user inputs, with minimal delays.<br />
        • The app should support high loads during peak booking periods without crashing or slowing down.<br />

    **2. Security**<br />
        • The app must ensure data security.<br />
        • User profiles and sensitive information should be protected from unauthorized access.<br />
        • The payment process must have to be a secure way.<br />

    **3. Compatibility**<br />

        • The app should work on both iOS and Android platforms.<br />
        • The app should be compatible with various screen sizes and orientations.<br />

      4. The app should ensure reliability without crashing or unexpected errors.<br />
      5. Make sure the scalability with potential feature updates and increase user traffic.<br />



