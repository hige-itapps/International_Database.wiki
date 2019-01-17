 - [Public Users](#public-users)
 - [Administrators](#administrators)

This document exists to give a basic rundown of the site's functionality for both public users and admins. 

# Public Users
All users are able to access the site's main features from the homepage, without needing to log in. From here, non-admin users can access 2 options:

## Database Search
The first main public functionality of the site is the ability to search profiles that are already stored within the database. Upon clicking this link, users are brought to a search page, where they can begin a search.

The initial search option is the 'basic search', where the user can specify strings to be searched for within any profiles' names, email addresses, affiliations, phone numbers, countries/territories, regions, areas, or languages. Strings are separated by spaces, and match any other strings that contain the full search string anywhere within it (ignoring capitalization). Also, placing double quotes around space-separated strings will consider them to be 1 string. Results that match any string will be returned (this is an OR search).

Example: if there is a user with the name 'John Smith', the searches 'John', 'john', 'abc smith', 'n', and '"n Smi"' will all match, while the strings 'Johnny', 'jon', and '"n Sre"' will all fail.

If the user clicks the 'advanced search' option, they gain the ability to search any combination of specific profile fields. Any fields searched for must appear in the result set (this is an AND search). Using this search, it is possible to find people who, for example, have earned a degree in Canada and can speak French.

Once the search has been confirmed, a list of profile cards will be presented to the user. If they did a basic search, each one will contain a summary of where the search terms were located within each profile. They may click the 'View Profile' button to visit a profile's specific page.

Upon visiting a page, the profile's full (public) information is layed out for the visitor to see. The visitor may click the 'Edit Profile' button to initiate a profile edit, which requires the verification of a confirmation code to proceed. This process is the same as that of creating a new profile, described below.

## Create A Profile
The second main public functionality of the site is the ability to create a new profile to be inserted into the database. Upon clicking this link, users are brought to the 'Profile Confirmation' page. 

From here, the user must enter a WMU email address that has not been used previously for another profile. Once entered, the user can press the 'Send Code' button, which will send a limited-time confirmation code to the specified address. Once this code is entered into the confirmation code box, the user can click 'Confirm Code', and upon success the screen will transform to a profile creation form.

This field consists of form inputs for each piece of information, which the user can specify as they wish. Notably, if an alternate non-WMU email address is specified, the WMU address will be hidden publicly and all site messages will be sent to the alternate address. Upon completion, the user can submit their application, which will be privately inserted into the database for administrator consideration.

# Administrators
Administrators must log in through CAS, using the 'Admin Login' link in the site footer, in order to access their tools. After login (which also requires the admin's Bronco NetID to be specified in the database), they get a third link on the homepage they can choose, called the 'Administrator Page'.

From here, admins can add and remove other administrators, can view the last time the database was backed up and reminder emails were sent out, and can save or remove a Site Warning message which, when specified, displays a warning that appears in a striped yellow banner at the top of all pages for all users. This can be used for when the admins want to schedule upcoming site maintenance, so that users can be aware of when the site will be down. Most importantly though, this page allows admins to view all pending profiles via a 'View Pending Profiles (X To Approve)' link at the top of the page.

This page functions identically to the public profile list page, except that it only shows pending profiles, as well as if they are 'New' or an 'Updated' profile. The admin can click on a profile to go to its page.

Within a pending profile's page, the admin can view all information about it, and can then choose to Approve, Deny, or Delete it. Each option also allows for the optional sending of an email to notify the profile owner of the status change. Approving a profile makes it immediately publicly visible, and if it was an update, the old version gets deleted. Denying a profile does not make it publicly visible, but will remove it from the pending profiles queue, and the profile owner will get the option to reuse the denied profile data should they wish to create or update their profile again. Deleting a profile immediately removes everything about it from the database.