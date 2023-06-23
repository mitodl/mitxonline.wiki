This page contains documentation which explains the functionality of MITx Online for learner and administrative users.  The documentation is divided into sections generally based on workflows and use cases that learners and administrative users perform within MITx Online.

# General
This section describes the general functionality of MITx Online for learners and administrators.

# Accounts

## Registration
Learners are able to register a new MITx Online account via the "Create Account" button on the home page.
On the account creation page, learners are first asked to enter their email address and complete a captcha.  If an account with the email entered already exists, then the user will be redirected to the sign in page and shown a banner indicating an account with that email already exists.

If the email entered doesn't match any existing account then the learner will be sent a verification email.  The verification email will contain a link to the registration details page where the learner is asked additional information in order to complete their registration.
The following fields are shown on the registration details page:
* First name (required)
* Last name (required)
* Full name (required)
* Public username (required)
* Password (required)
* Country (required)
* Year of birth (required)

Validations for these fields are detailed in [Profile Validations](#Profile validations)

Once the learner completes the registration details page, they are redirected to the "About you" page.  This page asks for the following information:
* Highest level of education (optional)
    * Drop-down
* Are you a (optional)
    * Collection of checkboxes: Student, Educator, Professional, Other.
    * If the learner selects Professional, they are shown additional optional fields.


## Login
The learner login process flow:
* Learner enters email and clicks "Continue"
* If the email doesn't match any existing learner record, an error message is shown: "Couldn't find your account"
* If the email matches an existing learner record, the learner is redirected to the password screen.
* If the learner enters in an incorrect password, an error message is shown: "Unable to login with that email and password combination"
* If the learner enters in the correct password, they are redirected to the MITx Online homepage.
## Sign out
When a learner signs out of MITx Online, any session with edX for the learner should also be ended.
## Profile
A learner's profile contains all of their demographic information.  Email and and password are not considered part of a learners profile.
### Profile validations
Validations are enforced for the following profile fields:
* First name (required)
    * Name cannot start with a special character ~!@&)(+:'.?,-, and cannot contain any of /^$#*=[]`%_;\\<>{}\"|
* Last name (required)
    * Name cannot start with a special character ~!@&)(+:'.?,-, and cannot contain any of /^$#*=[]`%_;\\<>{}\"|
* Full name (required)
    * Full name must be between 2 and 254 characters.
* Public username (required)
    * Username must be between 3 and 30 characters.
    * Username must be unique within MITx Online and edX.
* Country (required)
    * State must be defined if the country is United States or Canada.
* Year of birth (required)
    * Drop down.
### Requested information
### Updating
Learners are able to update all of their profile information, except username, from the profile page.  The profile page is accessible via the drop-down menu in the top-right of the application.
## Account management
A learner's account refers to the learner's email and password.
### Account validations
* Password (required)
    * Password must be at least 8 character and contain at least one letter and number.
### Changing email
A learner is able to change their account email address on the "Account" page which is accessed via the drop-down menu in the top-right of the application.

To change their email, a learner must:
* Enter a new email address that is:
    * Not associated with any learner.
    * A valid email address.
* Enter their password.
* Click the verification link in the verification email which is sent after successfully submitting the change email form.
### Changing password
A learner is able to change their account password on the "Account" page which is accessed via the drop-down menu in the top-right of the application.

To change their password, a learner must:
* Enter their existing password.
* Enter in a new password which conforms to the password validation.
* Enter the new password a second time.

# Courses and Programs
## Course structure
### Course
A course is the most basic structure to providing a user learning material through MITx Online.
### Course run
A course run represents the delivery of a course.  An MITx Online course might have multiple course runs, similar to how a college course may be offered in multiple semesters.  Course runs are associated with an edX course instance and various course run attributes are synchronized between MITx Online and edX using this association.

Course runs define dates for:
* The first and last days students can enroll.
* The first and last days for which the course is active.
* When the course run begins and the user can access course material.
* The day certificates should be available to users.
* The date beyond which the learner can not enroll in the paid course mode.
* The date beyond which the learner should not see link to this course run on their dashboard.

## Program structure
### Program
Programs contain a collection of courses that are expected to be completed together in order to earn a program certificate.  Courses are added to programs as either requirements or electives.
### Program run
A program run represents the delivery of a program.  A program may have multiple program runs that have been delivered at different times.  Each program run defines a first and last day for which the program run is active and users can enroll into the program.

## Enrollment
### Enrolling into a course run
A learner can enroll into a course run anytime between the course run's enrollment start date and enrollment end date.  If no enrollment end date is defined, the user can enroll anytime after the enrollment start date.
### Audit enrollment
If a learner enrolls into a course run without completing the payment process successfully, they will have a course run enrollment mode of `audit`.  This is the default course run enrollment mode.
### Verified enrollment
If a learner enrolls into a course run and completes the payment process successfully, they will have a course run enrollment mode of `verified`.
### Program enrollment
When a learner enrolls into a course run which is associated with a course, and that course is defined as a requirement or elective for one or more active programs, the learner will be enrolled into those active programs.
### Blocked countries
Countries can be associated with course runs in order to restrict learners in those countries from enrolling.
## Unenrolling
### Unenrolling from a course
A learner can unenroll from a course run via the dashboard page.  

If a course run is associated with a course that is a requirement or elective of a program then learner is also able to unenroll from the course run through the program drawer accessed via the dashboard page.  When a learner unenrolls from one or more course runs related by a program, the learner will remain enrolled in the program run.
### Unenrolling from a program
A learner can unenroll from a program run via the "My programs" tab on the dashboard page.  When a learner unenrolls from a program, the learner's course run enrollments are not changed.
## Grades
## Certificates
### Course certificates
### Program certificates

## Course about page
**Start dates**

**Enrollment access**

**Price**

## Dashboard page
The dashboard page is accessed via the drop-down menu in the top right of the MITx Online application.  For learners who have no active course or program enrollments, the page will display a link to the MITx Online home page.
### Courses
All of a learner's course run enrollments for course runs with an expiration date which is before or on the current date, or not define, are displayed in cards under the "My courses" tab.  

Learners are able to unenroll from a course run via the menu in the top-right of the course run enrollment card.

Learners are able to opt out of receiving emails related to a course run by clicking "Email settings" from the menu in the top-right of the course run enrollment card and then unchecking the "Receive course emails" checkbox inside the modal.  Clicking "Save" will persist this change and close the modal.

### Programs
All of a learner's program run enrollments are displayed in cards under the "My programs" tab.  The "My programs" tab is only displayed if the learner has a program run enrollment.

Learners are able to unenroll from a program run via the menu in the top-right of each program run enrollment card.

**Program drawer**
The program drawer displays all courses defined as requirements or electives for the related program.  The program drawer is accessed by clicking on the title or number of courses link of the program run enrollments cards displayed under the "My programs" tab.

If a learner is enrolled into a course run associated with a required or elective course in the program, then the course card in the program dashboard should display:
* The course run start date; if the course run end date is in the future or not defined.
* The course run end date; if the course run end date is in the past.
* "In progress" badge; if the course run end date is in the future or not defined, and the course run start date is in the past.

**Program record**
The program record is accessed via a link on the program dashboard.

* Sharing program record

* Partner schools

# Ecommerce
## Flexible pricing
### Request process
## Purchasing a course run product
### Checkout process
**Applying discounts**
**Discount codes**
**Flexible pricing**
## Refund process

# Email notifications
# Administration
## Accounts
### Change username guide
To update a learner's username:
* Update the username for the user record in the MITx Online Django admin
* Update the username for the user record in the edX Django admin
* Update the MITx Online username (UID) for the user social auths in the Micromasters admin, if applicable.
### Retire user guide
## Creating a course guide
This guide will walk you through the steps required to create a course which leaners can enroll in.
## Creating a program guide
This guide will walk you through the steps required to create a program which leaners can enroll in.
## Ecommerce
### Creating products guide
This guide will walk you through the steps required to create a product learners can purchase when paying for enrollment.
### Creating discounts guide
This guide will walk you through the steps required to create a discount learners can use for your product.
### Configuring flexing pricing guide
This guide will walk you through the steps required to create a flexible pricing structure that learners can apply for before paying for enrollment.
### Flexible pricing administration guide
This guide will walk you through the process of managing flexible pricing requests from learners.
# Hubspot
HubSpot is used by our internal marketing team to analyze and facilitate marketing for MITx Online.  To accomplish this, information from MITx Online is uploaded to HubSpot via HubSpot API calls.
## Contacts
Contacts are a HubSpot representation of MITx Online learners.  When a new learner account is created in MITx Online, a new HubSpot contact is created and associated with the learner account in MITx Online.

When a learner updates their profile or account in MITx Online, the corresponding HubSpot contact record is also updated.

The following learner information is synced with HubSpot contacts:
* Full name
* Year of birth
* Gender
* Company size
* Job Function
* Years of experience
* Leadership level
* Highest level of education completed
* Is a student
* Is a professional
* Is a educator
* Is a other

## Products

## Deals
A HubSpot deal represents a purchase or free enrollment into a course run.  The course run must be associated with a product within MITx Online.

Deals are created in HubSpot whenever a learner enrolls into a course run or attempts payment for a product.

The following details from MITx Online are sent to HubSpot when a learner enrolls or attempts payment, or their enrollment or payment are updated:
* Order Status
* Percent Discount
* Discount savings
* Discount Type
* Coupon Code
* Amount
* Close date
    * This value is equal to most recent update timestamp for the corresponding fulfilled order in MITx Online.

**Learner upgrades enrollment**
If the learner first enrolls into a course run for free and later pays for certified enrollment, the existing HubSpot deal associated with the course run enrollment will be updated.  After successful payment in MITx Online, a the HubSpot deal will have a populated close date, a deal stage of processed.

Unlike the example above, existing deals are not updated if they correspond to a different course or product.  For example, if a learner enrolls into courseA for free, then a HubSpot deal will be create.  If the learner later pays for courseB, then a new HubSpot deal will be created.

### Lines
Lines in HubSpot represent individual items that are part of a deal.  This is similar to items on a receipt - each item on the receipt would represent a line in HubSpot.  Lines are created at the same time as deals.  A line is updated whenever a learner enrolls or unenrolls from a course run.

The following details from MITx Online are included in HubSpot lines:
* Order Status
* Enrollment Mode
* Change Status
* HubSpot product ID
* Product version
* Product ID
* Product price
