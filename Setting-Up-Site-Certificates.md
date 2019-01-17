These are instructions on how to generate and utilize SSL certificates with the HIGE server. Some actions will require administrator priviliges, which can be invoked by typing 'sudo' before any command.

1. ssh into server

2. navigate to /etc/httpd/ssl (this is where our ssl certificate related files are stored)

3. use the command "openssl req -new -newkey rsa:2048 -nodes -keyout <yourdomain>.key -out <yourdomain>.csr" (replace <yourdomain> with something like globalexpertise.wmich.edu)

4. fill out the prompted fields, example:

Country Name (2 letter code) [XX]: US

State or Province Name (full name) []: Michigan

Locality Name (eg, city) [Default City]: Kalamazoo

Organization Name (eg, company) [Default Company Ltd]: Western Michigan University

Organizational Unit Name (eg, section) []: Haenicke Institute

Common Name (eg, your name or your server's hostname) globalexpertise.wmich.edu

Email Address []: hige-it@wmich.edu

Leave challenge password and optional company name blank

5. Submit CSR, get certificate information (from email)

6. (Mostly following GlobalSign email instructions)  copy/paste the SSL certificate into a text file named <yourdomain>.crt (globalexpertise.wmich.edu.crt) starting from -----BEGIN CERTIFICATE----- going to -----END CERTIFICATE----- (the BEGIN and END declarations should be included in the file)

7. Check the certificate product type (for globalexpertise, it was "Managed SSL Service(OrganizationSSL)"), go to https://support.globalsign.com/customer/en/portal/topics/538410-root-certificates/articles, and find the appropriate article for the required intermediate certificate (for OrganizationSSL: https://support.globalsign.com/customer/en/portal/articles/1219303-organizationssl-intermediate-certificates)

8. Copy the appropriate certificate (for OrganizationSSL, it is "SHA-256 Orders (Default)"; just click 'View in Base64' to copy the text) into a new text file called intermediate.<yourdomain>.crt (intermediate.globalexpertise.wmich.edu.crt)

9. Move both files into the /etc/httpd/ssl if they're not already in that directory

10. Edit the apache virtualhost configurations, found at /etc/httpd/conf.d/ssl.conf (Also make a backup just in case)

11. Make a new virtualhost for the application if one doesn't already exist, or modify one that exists (If creating a new one, you can just copy the virtualhost for globalexpertise.wmich.edu and use it as the base; You'll need to modify the DocumentRoot and ServerName/ServerAlias to fit your needs). Make sure the SSL lines point to the appropriate files that include <yourdomain> in their names (do a ctrl+F search to find any references using the old name within the new virtualhost). P.S.- any lines starting with # are comments, and can be safely ignored. I've commented out some lines that were previously used, but are no longer needed, so that they can be looked at again in the future if necessary.

12. Run "apachectl configtest", which will check the file's syntax to make sure it is valid. If it isn't, then you'll have to do some debugging to solve the issue.

13. Restart the server with "apachectl restart" - this might require 'sudo' to work properly. If everything worked correctly, no errors should be returned.

14. Assuming there were no errors, the new URL should now give you an SSL connection when you visit it. Depending on your actions during development, it's possible for your browser to have cached a redirect to a different url on the same server, in which case you will need to clear it out. To do this, after being redirected, do a 'Hard Refresh' (in Chrome, hit F12, right-click on the refresh button, and select 'Empty Cache and Hard Reload'). Then, re-type the URL and it should direct you to the correct location this time.