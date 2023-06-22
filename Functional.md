This page contains documentation which explains the functionality of MITx Online for learner and administrative users.  The documentation is divided into sections generally based on workflows and use cases that leaners and administrative users perform within MITx Online.

# General
This section describes the general functionality of MITx Online for learners.

# Accounts

## Registration
## Login
## Sign out
## Password management
## Profile
### Validations
### Requested information
### Updating
## Account management
### Changing email
### Changing password

# Courses and Programs
## Course structure
### Course
A course is the most basic structure to providing a user learning material through MITx Online.
### Course run
A course run represents the delivery of a course.  An MITx Online course might have multiple course runs, similar to how a college course may be offered in multiple semesters.  Course runs are associated with an edX course instance and various course run attributes are synchronized between MITx Online and edX using this association.

Course runs define dates for:
* The first and last days students can enroll.
* The first and last days for which the course is active
* When the course run begins and the user can access course material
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
A leaner can enroll into a course run anytime between the course run's enrollment start date and enrollment end date.  If no enrollment end date is defined, the user can enroll anytime after the enrollment start date.
### Audit enrollment
If a learner enrolls into a course run without completing the payment process successfully, they will have a course run enrollment mode of `audit`.  This is the default course run enrollment mode.
### Verified enrollment
If a learner enrolls into a course run and completes the payment process successfully, they will have a course run enrollment mode of `verified`.
### Program enrollment
When a leaner enrolls into a course run which is associated with a course, and that course is defined as a requirement or elective for one or more active programs, the learner will be enrolled into those active programs.
### Blocked countries

## Unenrolling
### Unenrolling from a course
A leaner can unenroll from a course run via the dashboard page.  

If a course run is associated with a course that is a requirement or elective of a program then leaner is also able to unenroll from the course run through the program drawer accessed via the dashboard page.  When a learner unenrolls from one or more course runs related by a program, the learner will remain enrolled in the program run.
### Unenrolling from a program
A learner can unenroll from a program run via the "My programs" tab on the dashboard page.  When a learner unenrolls from a program, the leaner's course run enrollments are not changed.
## Grades
## Certificates
### Course certificates
### Program certificates

## Course about page
**Start dates**
**Enrollment access**
**Price**

## Dashboard page
### Courses
### Programs
**Program drawer**
**Program record**
* Sharing program record
* Partner schools


