 - [Table Definitions](#table-definitions)
 - [Automatic Database Backups](#automatic-database-backups)

For general database information, like how to create or remove records, please see the IEFDF wiki's Database page.

# Table Definitions
At the time of writing, there are 16 tables in the database. These are listed below, each one with a bullet-point list of every field it has. Some tables have fields which are *foreign keys* on other table’s fields, meaning they depend on them; if you wish to remove the record the foreign key refers to, you must either change the foreign key or delete the associated record first. Fields followed by 'PK' are the primary keys for their tables.

**1. administrators** – Holds information about the system’s administrators. These people are able to approve or deny new user profiles, as well as access the administrator page.
 - **broncoNetID [VARCHAR(20)] PK** – The user’s BroncoNetID.
 - **name [VARCHAR(100)]** – The user’s name.
 
**2. countries** – A static list of all the possible countries/territories choices that the user can choose from, obtained from https://github.com/raramuridesign/mysql-country-list/blob/master/mysql-country-list.sql.
 - **id [INT(11)] PK** – The country’s auto-incrementing ID.
 - **country_code [VARCHAR(2)]** – The country's 2-letter code.
 - **country_name [VARCHAR(100)]** – The name of the country.

**3. country_experience** – A static list of all the possible country experience choices that the user can choose from.
 - **id [INT(11)] PK** – The experience’s auto-incrementing ID.
 - **experience [VARCHAR(40)]** – The name of the experience.

**4. emails** – Stores emails that have been sent out to various users
 - **id [INT(11)] PK** – The email’s auto-incrementing ID.
 - **address [VARCHAR(254)]** – The address of the email receiver.
 - **message [VARCHAR(100)]** – The email's body.
 - **subject [TEXT]** – The email's subject.
 - **time [TIMESTAMP]** – The time this message was sent.

**5. issues** – A static list of all the possible issues choices that the user can choose from.
 - **id [INT(11)] PK** – The issue’s auto-incrementing ID.
 - **issue [VARCHAR(50)]** – The name of the issue.

**6. language_proficiencies** – A static list of all the possible language proficiency choices that the user can choose from.
 - **id [INT(11)] PK** – The proficiency level’s auto-incrementing ID.
 - **proficiency_level [VARCHAR(25)]** – The name of the proficiency level.

# Automatic Database Backups
The production server is set to run the program /scheduled_tasks/DailyBackup.php twice a day, which creates a new SQL dump of all the data in the database(not including the schema itself) to the /backups/ directory each time. These backup files can be imported similarly to the schemas above, in case of an emergency. Only the backups from the last 24 hours are saved in /backups/; however, older backups can be found through the operating system's automated filesystem backups as well.