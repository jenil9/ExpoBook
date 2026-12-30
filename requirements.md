# ExpoBook: Software Requirements Specification

| Version | Date | Status | Change |
|---|---|---|---|
| 0.1 | 29 Dec 2026 | Draft | Introduction, user roles, authentication |
| 0.2 | 30 Dec 2026 | Draft | Shows, stall booking, payment, cancellation, notifications, V1 scope |

## 1. Introduction

### 1.1 Purpose
This document defines what ExpoBook must do. Component design is documented separately in the low-level design.

### 1.2 Product overview
ExpoBook is a stall booking platform. An organiser publishes a show with a price for each stall. A vendor picks a stall, holds it for 5 minutes, makes a simulated payment and receives a confirmed booking.

### 1.3 Scope of V1
- Signup and login
- Creating, publishing, editing and cancelling shows
- Viewing the stall layout and availability
- Holding, paying for, confirming and cancelling bookings
- Automatic release of unpaid holds
- Email notifications for bookings and cancellations

### 1.4 Definitions
| Term | Meaning |
|---|---|
| Organiser | A user who lists and manages shows |
| Vendor | A user who books stalls |
| Visitor | A person who is not logged in |
| Show | A one-day event with stalls for booking |
| Draft | A saved show that is not yet published |
| Last booking date | The date, set by the organiser, up to which vendors can book and cancel |
| Hold | A temporary 5-minute reservation of a stall pending payment |

## 2. User roles
| Role | Can do |
|---|---|
| Organiser | Manage their own shows from an individual dashboard |
| Vendor | Browse shows open for booking on a common dashboard, book stalls and manage their bookings |
| Visitor | Browse shows and sign up |

## 3. Functional requirements

### 3.1 Authentication

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| AUTH-1 | A visitor can sign up as an organiser or a vendor. | No approval is needed. An email and a mobile number can each be registered only once. An account has exactly one role. | V1 |
| AUTH-2 | A user can log in with email and password. | An organiser reaches their own dashboard. A vendor reaches the common show dashboard. | V1 |
| AUTH-3 | A visitor can browse shows without logging in. | Holding a stall requires a vendor login. | V1 |
| AUTH-4 | A user can log out. | The account can no longer be used on that device without logging in again. | V1 |
| AUTH-5 | A user can log in with a mobile OTP. | The user enters their registered mobile number, then the OTP sent to it, and reaches the same dashboard as with a password. A wrong or expired OTP is refused. | V1 |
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

### 3.2 Organiser: shows

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| SHOW-1 | An organiser has a dashboard of their own shows. | It lists current shows (including drafts) and past shows, and has an option to create a new show. | V1 |
| SHOW-2 | An organiser can create a show. | The organiser enters the show details and a price for every stall. No bank or UPI details are collected. | V1 |
| SHOW-3 | An organiser can save a show as a draft. | Vendors and visitors cannot see a draft. | V1 |
| SHOW-4 | An organiser can publish a show. | Publishing requires all required details and all stall prices. The show then appears to vendors and visitors. | V1 |
| SHOW-5 | An organiser can edit a published show. | Text details and prices of available stalls can be changed. Date and venue cannot be changed after the first booking. | V1 |
| SHOW-6 | An organiser can view a show's bookings. | The layout shows each stall's state. A list shows each booked vendor's name, mobile number, email, stall and amount paid. | V1 |

**Show details**

| Field | Required |
|---|---|
| Name | Yes |
| Description | Yes |
| Show date | Yes |
| Start and end time | Yes |
| Venue | Yes |
| City | Yes |
| Last booking date (not after the show date) | Yes |
| Banner image | No |

All shows use the same stall layout in V1.

### 3.3 Vendor: browsing and booking

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| BOOK-1 | A vendor sees shows as cards on a common dashboard. | Only published shows open for booking are listed. Hovering over a card shows its details. | V1 |
| BOOK-2 | A vendor can open a show and view its stall layout. | Available, held, booked and the vendor's own stalls are shown in different colours. | V1 |
| BOOK-3 | A vendor can select an available stall. | A toolbar shows the stall's details and price, with a Book button. | V1 |
| BOOK-4 | A vendor confirms the selection before the stall is held. | Book opens a confirmation window. Confirming holds the stall and opens the payment window with a 5-minute countdown. | V1 |
| BOOK-5 | A held stall is unavailable to other vendors. | Other vendors see it as held and cannot book it. | V1 |
| BOOK-6 | An unpaid hold is released. | When the countdown ends, or the vendor presses Back or Cancel, the stall shows as available. Closing the browser leaves the hold until the countdown ends. | V1 |
| BOOK-7 | A vendor can book only one stall per show. | A vendor with a hold or booking for a show cannot hold another stall in it. | V1 |
| BOOK-8 | A vendor can view their bookings. | "My bookings" lists each booking with its show, stall, amount and status. | V1 |

### 3.4 Payment

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| PAY-1 | A vendor can pay for a held stall through a simulated payment. | No real money is moved. The payment can succeed or fail. | V1 |
| PAY-2 | A successful payment confirms the booking. | A confirmation window is shown, with an option to return to the home page. | V1 |
| PAY-3 | A failed payment can be retried. | The vendor returns to the payment window and the 5-minute countdown restarts. | V1 |
| PAY-4 | A vendor who pays but gets no booking is refunded. | The vendor is told that the booking was not made and that the payment is refunded. | V1 |

### 3.5 Cancellation

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| CAN-1 | A vendor can cancel a booking from "My bookings". | Allowed up to the last booking date. A full refund is started and the stall becomes available. | V1 |
| CAN-2 | A vendor can book again after cancelling. | Allowed in the same show while booking is open. | V1 |
| CAN-3 | An organiser can cancel a whole show. | Allowed before the show date. Every booking is cancelled with a full refund, and the show is no longer open for booking. An organiser cannot cancel a single booking. | V1 |

### 3.6 Notifications

| ID | Requirement | Acceptance criteria | Release |
|---|---|---|---|
| NOTIF-1 | A vendor is emailed when a booking is confirmed. | The email states the show, date, venue, stall and amount. | V1 |
| NOTIF-2 | A vendor is emailed when a booking is cancelled. | Sent for cancellation by the vendor or of the show. The email states the refund amount. | V1 |

## 4. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Security | Passwords are never stored as plain text. |
| NFR-2 | Security | Logins expire. |
| NFR-3 | Authorisation | Role permissions are enforced by the backend, including for direct API calls. |
| NFR-4 | Authorisation | An organiser can see and change only their own shows. |
| NFR-5 | Consistency | A stall is never double-booked, even under concurrent requests. |
| NFR-6 | Consistency | A vendor never gets more than one stall in a show, even under concurrent requests. |
| NFR-7 | Verification | NFR-5 and NFR-6 are proven by automated tests and load tests. |

## 5. Out of scope for V1
- Google login, password reset, email verification and an admin role
- Multi-day shows
- Booking more than one stall, including adjacent stalls
- Waitlist
- Stall categories and category limits
- Different layouts for different shows
- Real payments
