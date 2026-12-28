# Creating Database in GCP

## Objective

This lab shows how to create a managed MySQL database in Google Cloud and connect to it from the browser-based Cloud Shell. I created the instance, logged in with the root account, and built a small guestbook database with sample records. Managed databases are common in real environments, so knowing how to connect securely, with SSL and strong credentials, is an important cloud security skill.

## Skills Learned

- Creating a Cloud SQL for MySQL instance in Google Cloud
- Opening Cloud Shell and selecting a project
- Connecting to a Cloud SQL instance with the mysql client and the --ssl-mode=REQUIRED option
- Creating a database, a table with an auto-incrementing primary key, and inserting records
- Querying and listing data with SELECT and SHOW DATABASES
- Troubleshooting command-line errors while connecting to a cloud database

## Tools Used

- Google Cloud Console
- Cloud SQL for MySQL
- Cloud Shell
- gcloud CLI (gcloud sql instances list)
- mysql client

## Steps

### Task 1: Create the Database Instance

I opened the Cloud SQL page in the Google Cloud console and made sure the correct project was selected. I created a MySQL instance, set a root password, and kept the default settings. The instance showed that it was being created.

![Ref 1: Cloud SQL instance being created](images/ref1.png)

*Ref 1: The Cloud SQL overview for a MySQL 8.4 instance, with the message that the instance is being created.*

After the instance finished provisioning, the overview showed the instance as running, with a getting-started checklist for importing data.

![Ref 2: Cloud SQL instance ready](images/ref2.png)

*Ref 2: The Cloud SQL overview after creation, with the instance running and the Learn the basics checklist.*

### Task 2: Connect to the Instance in Cloud Shell

I opened Cloud Shell from the console. The terminal started in the project bonus-lab-3-491819.

![Ref 3: Cloud Shell terminal](images/ref3.png)

*Ref 3: The Cloud Shell terminal open to the project bonus-lab-3-491819.*

I ran into problems at first. Typing guestbook alone returned a "command not found" error, and I needed to check the command syntax. I then used gcloud sql instances list to confirm that the instance was RUNNABLE. Next, I connected with the mysql client, the instance's IP address, the root user, and the --ssl-mode=REQUIRED option. I entered the root password when prompted, and the MySQL prompt appeared.

![Ref 4: Instance status and mysql login](images/ref4.png)

*Ref 4: The gcloud sql instances list output showing the instance as RUNNABLE, followed by the mysql login and the MySQL welcome message.*

### Task 3: Create the Database and Insert Data

I created a database named guestbook and selected it with the USE command.

![Ref 5: Create database and table, insert records](images/ref5.png)

*Ref 5: The CREATE DATABASE guestbook, USE guestbook, and CREATE TABLE entries commands, followed by two INSERT statements.*

The entries table had three columns: guestName, content, and entryID, which is an auto-incrementing primary key. I inserted two records, "first guest" and "second guest."

I then queried the table with SELECT * FROM entries, which returned both records with their IDs.

![Ref 6: Query results from the entries table](images/ref6.png)

*Ref 6: The SELECT * FROM entries output with two rows, first guest and second guest.*

Finally, SHOW DATABASES listed guestbook among the other databases on the server.

![Ref 7: SHOW DATABASES output](images/ref7.png)

*Ref 7: The SHOW DATABASES output listing guestbook along with the default system databases.*

## Lessons Learned

- Connecting with --ssl-mode=REQUIRED makes sure the connection is encrypted, so the root password and the data are not sent in clear text.
- The root account has full control of the database. Production systems should use separate accounts with only the privileges each application needs.
- An auto-incrementing primary key gives each record a unique ID, which is useful for tracking and auditing entries.
- Troubleshooting connection errors in Cloud Shell usually comes down to the correct command syntax and the instance's status.
