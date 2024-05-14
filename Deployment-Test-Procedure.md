# Preparation

1. download a backup of database
2. copy database to `_bak_YYYY`
3. lock down the site

a) Copy `.htaccess.restricted` over `.htaccess`

b) This will still let through PayPal callbacks but block everything else

4. change price per entry to $1.00

# Public User Journey

## A user may see calls to register as a contestant

## A user may see calls to register as a judge or steward

# Carry-over User Accounts

## A person with an existing account

- can log in
- can edit their info
- can add an entry

## A person with an existing account and they have forgotten their password

- can request password reset

# Contestant User Journey

## A contestant may register

- registration system works
- registration screen:
  - has Australia and New Zealand as top choices for country
  - has Westgate as top choice for club
  - does not ask user for AHA membership number
- user can log in after being logged out
- info screen:
  - does not ask user for AHA membership number

## A registered user can add entries

- works registering a single entry in Category A
- works registering a second entry in Category A
- restricted from registering a third entry in Category A
- works registering a single entry in Category B
- works collecting allergen information
- works registering a Speciality entry
  - speciality entry prompts for details

## A registered user with entries can pay for those entries

- attempted but aborted attempt to pay works
- successful attempt to pay works
- user can print bottle labels
- QR codes appear on those labels

## A registered user may sign up as a judge or steward

- the CTA appears on the main site
- the judge/steward registration process works
  - no venue needs to be selected on the judge form
  - no venue needs to be selected on the steward form
- enrolling as judge assign user to sole available location in admin dashboard
- enrolling as steward assign user to sole available location in admin dashboard

# Judge User Journey

- A user may register as a judge
- The registration form:

  - does not ask user for AHA membership number
  - does not require specifying a judging session

- Judges are automatically enrolled into the sole available location

# Steward User Journey

- A user may register as a steward
- The registration form:

  - does not ask user for AHA membership number
  - does not require specifying a judging session

- Stewards are automatically enrolled into the sole available location

# Admin functions

## Information Display

- paid entries displayed
- unpaid entries displayed

## Organising the Competition

- go to "Administration: Tables"

Admin -> Organizing -> Manage Tables

- run through steps 1 to 2, and 5 to assign judges/stewards, define tables, and assign judges and stewards to tables

Step 3 is not used with queued judging.

Step 4 doesn't appear necessary with only a single judging session.

- put competition into comp mode
- judges should be available
- stewards should be available
- pull sheets should be available

> Admin -> Admin Dashboard -> Reports -> Pullsheets -> All By Table - Entry Nos

- pull sheets should have page-breaks between each table/style

# Competition Simulation (Bulk Test)

- restore the database
  - delete main db
  - copy backup across
  - fix perms 

Cpanel -> Databases and assign correct user to new database

- establish a MariaDB reverse tunnel
- use [Westgate Brewers BCOE&M Test Data Generator](https://github.com/cgspeck/westgate-bcoem-testdata) to populate competition data
- while the site is in "Manage Mode", go to "Administration: Tables"

> Admin -> Organizing -> Manage Tables

- run through steps 1 to 2, and 5 to assign judges/stewards, define tables, and assign judges and stewards to tables
- switch Tables to "Competition Mode"
- use the Test Data Generator above to prepare a score spreadsheet
- use score upload tool to upload score spreadsheet
- check admin area
- set all closing dates, session dates and award ceremony to the past
- check admin area

  - should see a "Publish Results" and "Launch Award Presentation" button

- check awards presentation
- publish results & check working

# Cleanup

-  restore database backup - copy `..._bak_yyyy` over source and delete `..._bak_yyyy`
  - delete main db
  - copy backup across
  - fix perms
-  remove site restrictions

>  `cp .htaccess.unrestricted .htaccess.`

