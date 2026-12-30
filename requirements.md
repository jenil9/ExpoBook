# ExpoBook: Software Requirements Specification

| Version | Date | Status | Change |
|---|---|---|---|
| 0.1 | 29 Dec 2026 | Draft | Introduction, user roles, authentication |

## 1. Introduction

### 1.1 Purpose
This document defines what ExpoBook must do. Component design is documented separately.

### 1.2 Product overview
ExpoBook is a stall booking platform. An organiser publishes a floor layout of stalls, each with a price and category. A vendor picks a stall for a day, holds it for 5 minutes, makes a simulated payment and receives a confirmed booking.

### 1.3 Scope
- Viewing the layout and stall availability
- Holding, paying for, confirming and cancelling bookings
- Automatic release of unpaid holds
- Booking adjacent stalls together
- Waitlist for released stalls

### 1.4 Definitions
| Term | Meaning |
|---|---|
| Organiser | A user who lists and manages shows |
| Vendor | A user who books stalls |
| Visitor | A person who is not logged in |
| Hold | A temporary 5-minute reservation of a stall pending payment |

## 2. User roles
| Role | Can do |
|---|---|
| Organiser | Manage their own shows from an individual dashboard |
| Vendor | Browse all listed shows on a common dashboard and book stalls |
| Visitor | Browse shows and sign up |

## 3. Functional requirements

### 3.1 Authentication

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| AUTH-1 | A visitor can sign up as an organiser or a vendor. | No approval is needed. An email can be registered only once. An account has exactly one role. | V1 |
| AUTH-2 | A user can log in with email and password. | An organiser reaches their own dashboard. A vendor reaches the common show dashboard. | V1 |
| AUTH-3 | A visitor can browse shows without logging in. | Holding a stall requires a vendor login. | V1 |
| AUTH-4 | A user can log out. | The account can no longer be used on that device without logging in again. | V1 |
| AUTH-5 | A user can log in with a mobile OTP. | To be defined for V2. | V1|
| AUTH-6 | A user can log in with Google. | To be defined for V2. | V2 |
| AUTH-7 | A user can reset a forgotten password through an email notification. | To be defined for V2. | V2 |

**Signup fields**

| Field | Organiser | Vendor |
|---|---|---|
| Name | Required | Required |
| Email | Required | Required |
| Password | Required | Required |
| Mobile number | Required | Required |
| Organisation name | Required | Not collected |
| Vendor name | Not collected | Required |



### My wordings from this point

2. Organizer list the show

on organizer dashboard it will list show organizers current listed show ,their past show and option to create new show
create new show will go to next dashboard will they will select layout, dates,other metadat of show, seat layout,payment detail related stuff and puliush option 
regarding stall layout will dependbased on identifying which tool to use.

3.Vender Browse stall

  on vendor dashboard, they will see list of shows as card when hover see metadata when click they will see a dashboard containing seat layout and book seat mark different colour choose anu stall and thier info will be in toolbar clcik on book nd they will go to confirmation window then timeout window when timeout window stall is hold any other try to book will see hold state. payment fail back to same window , paymrnt pass, a new window showing confirmation ,and option to go back to home
one vendor can book one stall

4. Payment will depend on which tool avaolable other specifcation in low leel design

5. cancellation
   Vendor cancelattion option in My bookings option and initiated refund and email
   Organizer cancellation initiate refund and email 

   6. if hold stall released if not boked appriopiate colour will how elese 

   for version one lets do one thing one consistent layout for all shows
   