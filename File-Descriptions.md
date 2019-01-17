- [/client/](#client)
- [/maintenance/](#maintenance)
- [/scheduled_tasks/](#scheduled_tasks)
- [/server/](#server)
- [/sql/](#sql)
- [/tests/](#tests)
- [/uploads/](#uploads)
- [/vendor/](#vendor)
- [other files and directories](#other-files-and-directories)

This page details each directory and file within the project, to a general degree.

# /client/
Files that are loaded for primarily client-side interaction are stored here.

The first 4 directories listed below correspond to the different pages of the site. Each one contains a .php file which contains the html structure of the page and retrieves data upon being loaded, as well as a .js file which acts primarily as the AngularJS controller for that page, among other javascript code.

## /administrator
This page is accessible only by administrators defined in the database. On this page, they are able to add and remove other admins, modify the optional site warning banner, view the times that the database was last backed up and the profile owner reminder emails were last sent, and access the pending profiles list.

## /profile
This page represents a single profile, however, it can be rendered in different states. 

If a new user accesses this page, they get the ability to fill out and interact with each field, and then submit the profile. 

If a user accesses an existing profile, they can view its public information, and choose to update it if they can provide the correct credentials.

Administrators can see all the profile's information, and can approve, deny, or delete each one.

## /profile_list
This page allows users to search for profiles via strings and individual fields to retrieve the profiles they desire. Administrators can also use this page to view all pending profiles.

## /home
This page simply exists to allow users to redirect to other pages that they are allowed to view.

## /images
Site images are stored here. Currently only a WMU *W* icon exists.

## /include
Client-side dependencies are stored here. These are documented in more detail elsewhere.

Additionally, some other generic client-side code is stored here, including:

 - **head_content.html** - Contains html code which is injected into each page's head section

 - **noscript.html** - Contains html code which is injected into a page if Javascript is disabled

 - **outdatedbrowser.js** - Contains javascript code which modifies the page if it detects that the browser is outdated and can't properly support the site's features

 - **permission_denied.html** - Contains html code which is injected into a page by PHP instead of the main content if the user is not allowed to view the page

 - **site_banner.php** - Contains html code which is injected at the top of each page of the site, that functions as the site's visual banner (including the site icon and text. PHP is used to include a logout button if the user is currently signed in through CAS.

 - **site_footer.php** - Contains html code which is injected at the bottom of each page of the site, that functions as the site's visual footer (including contact information). PHP is used to find the current year, used for the copyright notice.

Lastly, font files for Open Sans and Source Sans Pro are stored here.

## /style
The site's CSS stylesheet, *style.css*, is stored here. This is currently the only css sheet defined, as there are no separate ones for each individual page.

## api.php
This is the site's API, used by AJAX javascript calls from various pages. This is used to run appropriate server functions and return results.

## favicon.ico
The site's shortcut icon.

## index.php
This is used to redirect users accessing the base URL to the homepage.

## maintenance.php
This is a maintenance page that users are temporarily routed to whenever the site is undergoing maintenance. This works by temporarily copying over the .htaccess file from /maintenance/ to the /client/ directory.

# /maintenance/
A single .htaccess file is stored here. The idea is that during site maintenance, it can be copied to the /client/ directory, which in effect will route all regular users to the /maintenance.php page. It is possible to specify IP addresses which are ignored, so that admins can still access the site during maintenance.

# /scheduled_tasks/
This directory contains programs which are meant to be run regularly by the operating system. In Linux, these tasks are carried out via cron jobs. Tasks include:

 - *DailyBackup.php* - Backs up the database by creating dump files in the /backups directory, occurs twice a day. 

 - *BiAnnualReminderEmails.php* - Sends a site reminder email to every profile owner, occurs twice a year. 

 - *DailyPendingProfileReminders.php* - Sends a pending profiles reminder email to the server email account, occurs twice a day. 

# /server/
Most server-side functions exist here.

 - **DatabaseHelper.php** - The most important PHP helper class. This contains plenty of useful methods for communicating with the database. For example, it can submit profiles, verify users as administrators by using Bronco NetIDs, and add new admins. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

 - **EmailHelper.php** - PHP helper class for sending emails. This heavily relies on the PHPMailer dependency to work.

 - **Logger.php** - This is used by various other PHP classes to log errors and other useful information out to files in /logs/

 - **SiteWarning.php** - This simply loads an HTML site warning if one is specified in the database, which is injected near the top of each page of the site.

# /sql/
This contains sql file representations of the database which can be used to set up a database from scratch.

 - **schema.sql** - The entire structure of the database is stored here. This file must be imported first to create the database used in this project.

 - **data.sql** - Additional static information (currently only default values for the variables table) is stored here. This file must also be imported into the database for the project.

# /tests/
Unit tests were set up for the IEFDF project, but currently are not implemented here. This directory could be used if unit tests are made.

# /vendor/
This directory is primarily used for unit tests, with Composer. See the IEFDF project for more details.

# Other Files And Directories
**/logs/** contains log files created by php server functions

**/backups/** contains sql backup dumps create by /scheduled_tasks/DailyBackup.php

**/PHPMailer/** is a dependency required by /server/EmailHelper.php to send out emails

**/CAS/** is a dependency required in order to allow WMU users to login using the CAS system.

**config.ini** is a global configuration file which is supposed to be modified to match the current server's needs. This was designed specifically to eliminate the need to hard-code static values into the project files.

**sample_config.init** This is just the public config.ini stored within the repository, which is meant to be renamed to "config.ini" after its values have been modified to match the current server's needs.

And lastly, there are some standard git files which appear in all git projects.