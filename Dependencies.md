This project includes a number of dependencies on other libraries to fully function. These are all hosted within this repo.

# AngularJS (version 1.6.6)
## /client/include/angular.min.js
This is the JavaScript framework upon which much of the client-side interactivity is built. It is what allows for easy separation of the view and controller, as well as dynamic variable binding.

# jQuery (version 3.2.1)
## /client/include/jquery.min.js
A very popular JavaScript library that AngularJS uses. Technically, AngularJS may be functional without it, as it includes its own minified jQuery fallback, but for now it's there just in case. It used to be used for some other bits of client side interactivity before being replaced with AngularJS code.

# Bootstrap (version 3.3.7)
## /client/include/bootstrap-3.3.7-dist
Used to easily achieve more modern-styled elements and responsive design. Allows the site to change its looks across many devices to keep looking good.

# phpCAS (version 1.3.5)
## /CAS/phpCAS
This library allows the site to securely connect to WMU's CAS servers to create login sessions using Bronco NetIDs. Without this, there would be no good way to verify users. A config.php file is stored in the root /CAS directory.

# PHPMailer (version 6.0.2)
## /PHPMailer
Allows the system to easily connect to mail clients to send emails to users.