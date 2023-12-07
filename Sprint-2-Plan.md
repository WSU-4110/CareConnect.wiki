
# **Sprint 2 Plan**

## Sprint 2 Meeting Details (Meeting held on 10/09/2023)

All members of CareConnect met in person on 10/09/2023 to talk about what needs to be accomplished for Sprint 2. We decided that we must finalize the registration and login interfaces by adding a verification process and an opportunity for users to reset their account password. Also, we agreed to add a profile customization interface, completing the HomePage by starting the search functionality and adding discussion threads.

### User Stories

1. "As a CareConnect user, I must have confirmation that my email is verified for future references."
* Set up an email verification process.
* Send the verification to the user's email.
* Connect to the database and grant access to verified emails.
2. "As a CareConnect user, I must be able to reset my password in case I forget it."
* Create "Forgot Password" option for users who are logged out to still be able to reset their password.
* Send user verification email.
* Allow verified users to reset their password.
* Create "Reset Password" for users who are currently logged in.
* Require the user's old password or email verification to update password.
* Allow verified users to reset their password.
* Connect to and update the database with the user's new password for future logins.
3. "As a CareConnect user, I need to update and change information about myself on my profile."
* Create a page for profile updating.
* Display current information about the user.
* Allow user to change and update their information.
* Connect to and update database once the user saves their changes.
4. "As a CareConnect user, I want to be able to search through the Home Page to find what I am looking for easier."
* Create search functionality.
* Link to and display keywords from the page once the user searches for something. 
* Redirect the user to the location of the keyword when they choose from search bar.
5. "As a CareConnect user, I want to have the opportunity to interact with other users, share my thoughts, and read theirs."
* Create Discussion Threads Page.
* Give users a platform to interact with each other.
* Allow users to create new threads.
* Grant users access to other created threads.
* Give users permission to interact with other threads by commenting, liking threads and liking comments.


## Tasks

**Saifur Sabbir/ Prangon Talukdar:**

* Forgot Password Page that will allow users to reset their password if they are logged out. -> FR.4 Forgot Password Management
* Password Recovery Page that will allow already logged-in users to change their password from within the app. -> FR.7 User Account Recovery
* Email Verification process for users to verify their email when creating an account, resetting or forgetting their password. -> FR.5 Email Verification Process


**Kawsar Islam/ Burahaun Uddin:**

* Completing Home Page UI, so users can interact with other users and their posts. -> FR.8 Anonymous User Option
* Adding a Search functionality to the Home Page, allowing users to search for content throughout the page. -> FR.15 Search Functionality


**Mohan Sreeramulu:**

* Completing the user profile customization page, which will allow users to update their information, and change any current information about themselves. -> FR.6 User Profile Customization

**Lucas Prifti:**

* Creation of the Discussion Threads, which will allow users to come together share their thoughts and interact with each-other -> FR.10 Interactive Discussion Threads 


-------------------------------------------

Additionally, we will be working together on creating the mechanism for our user feedback. -> NF6. User Feedback Mechanism.

