![](https://imgur.com/a/QC9uOdJ)

# 3.1 Task 1: Get Familiar with SQL Statements
The objective of this task is to get familiar with SQL commands by playing with the provided database. We
have created a database called Users, which contains a table called credential; the table stores the
personal information (e.g. eid, password, salary, ssn, etc.) of every employee. In this task, you need to play
with the database to get familiar with SQL queries.

MySQL is an open-source relational database management system. We have already setup MySQL in
our SEEDUbuntu VM image. The user name is **root** and password is **seedubuntu**. Please login to
MySQL console using the following command:
`$ mysql -u root -pseedubuntu`

After login, you can create new database or load an existing one. As we have already created the Users
database for you, you just need to load this existing database using the following command:
`mysql> use Users;`

To show what tables are there in the Users database, you can use the following command to print out
all the tables of the selected database.
`mysql> show tables;`

After running the commands above, you need to use a SQL command to print all the profile information
of the employee Alice. Please provide the screenshot of your results.

# 3.2 Task 2: SQL Injection Attack on SELECT Statement

SQL injection is basically a technique through which attackers can execute their own malicious SQL statements generally referred as malicious payload. Through the malicious SQL statements, attackers can stealinformation from the victim database; even worse, they may be able to make changes to the database. Ouremployee management web application has SQL injection vulnerabilities, which mimic the mistakes frequently made by developers.

We will use the login page from www.SEEDLabSQLInjection.com for this task. The login page
is shown in Figure 1. It asks users to provide a user name and a password. The web application authenticate
users based on these two pieces of data, so only employees who know their passwords are allowed to log in.
Your job, as an attacker, is to log into the web application without knowing any employee’s credential.

To help you started with this task, we explain how authentication is implemented in the web application.
The PHP code unsafe home.php, located in the /var/www/SQLInjection directory, is used to
conduct user authentication. The following code snippet show how users are authenticated.
