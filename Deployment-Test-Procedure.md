# Preparation

1. download a backup of database
2. copy database to `_bak_YYYY`
3. lock down the site
4. change price per entry to $1.00

# Public User Journey

## A user may see calls to register as a contestant

## A user may see calls to register as a judge or steward

# Contestant User Journey

## A contestant may register

- registration system works
- registration screen:
  - ...
- user can log in after being logged out
- info screen:
  - ...

## A registered user can add entries

- works registering a single entry in Category A
- works registering a second entry in Category A
- restricted from registering a third entry in Cagetory A
- works registering a single entry in Category B
- works registering a Speciality entry
  - speciality entry prompts for details (?)

## A registered user with entries can pay for those entries

- attempted but aborted attempt to pay works
- successful attempt to pay works

## A registered user may sign up as a judge or steward

- the CTA appears on the main site
- the judge/steward registration process works
  - no venue needs to be selected on the judge form
  - no venie needs to be selected on the steward form

# Judge User Journey

- A user may register as a judge
- The registration form:

    - ...

- Judges are automatically enrolled into the single scheduled session

# Steward User Journey

- A user may register as a steward
- The registration form:

    - ...

- Stewards are automatically enrolled into the single scheduled session

# Admin functions

## Information Display

- paid entries displayed
- unpaid entries displayed

## Organising the Competition

- put competition into comp mode
- judges should be avaliable
- stewards should be avaliable

# Bulk Test

- restore the database
- establish a MariaDB reverse tunnel
- use [Westgate Brewers BCOE&M Test Data Generator](https://github.com/cgspeck/westgate-bcoem-testdata) to populate competition data
- put comp into comp mode, assign judges, etc
- use tool above to prepare a score spreadsheet
- use score upload tool to upload score spreadsheet
- check admin area
- close comp 
- check admin area
- publish results
- check awards presentation

# Cleanup

-  restore database backup - copy `..._bak_yyyy` over source and delete `..._bak_yyyy`
-  remove password restriction in `.htaccess`

