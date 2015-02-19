# NOTES
* Make cancel button in table reservation process pages
* Make footer with contact information
* Change restaurant table management prototype
* Default booking through our web service on arbitrary day books table for full restaurant workday (resto opening time - closing time). If in future restaurants will prefer another layout, this is negotiable.
* We need opening and closing time of restos in db

# Tehnoloogiad ja kodeerimiskeeled
### Framework

* [Yii](http://www.yiiframework.com/)

### Database
* MySQL

### Languages
* HTML
* CSS
* PHP
* JavaScript
* JQuery

### Misc
* Composer

### Server
* Microsoft Azure

# Team responsibilities
* Olga Stepanova - testing, front-end, back-end
* Julia Sannikova - front-end
* Roman Shumailov - back-end
No team lead because everyone is irresponsible

# Task management
Every Thursday after lab we also have team meeting, where we discuss
1. What was done during the weekend by every team member
1. Update and make changes to plan, issues if needed


For tasks division and assigning we will be using git issue tracker system.

!Note. Olga will be in Italy 3-10th of March and we will be just sitting here being jealous.

# Project plan by phases

## Applicable to every phase
* (X)HTML validation (1p)
* CSS validation (1p)
* Design, content, JavaScript, server-side, database must be separated (1p)
* Follow MVC pattern

## Phase 1
* Git repository set up
* Prototype

## Phase 2

### General
* Project plan
* Project set up in test environment (Windows Azure server)
* Database is designed

### Functional
* Authentication system implemented (Our own registration system, 3rd party authentication (facebook)) (Olga)
* Basic design of all webapp pages (Julia)
* Connection with database enabled (Roman)

### Usage of development technics
* For database include JOIN and aggregation (i.e GROUP BY) usage (Roman)
* JavaScript (Olga)
* Authentification (Olga)
* Ajax (if not done push technology) (?)
* Disconnected usage? (?)
* Optimization (caching of restaurants' info, PHP) (?)
* Ajax viited (bookmarks) ? (?)
* Meldimine ? (?)
* Automated test (Roman/Olga/Julia)
* Performance testing (Roman/Olga/Julia)

## Phase 3 (Olga is on vacation in Italy an we all are very jealous)

### Functional
* Implement user profile editing (also connection with database)
* Try to implement proper password handling
* Implement restaurants grid display on main page
* Implement restaurants filtering on main page
* Make restaurants clickable
* Implement main design of main page
* Implement main design of booking (basic, without JavaScript) 1st phase (including restaurant description + Google Maps and filtration)
* Implement 2nd phase booking page (with automatic prefilling in case user is logged in)
* Implement 3rd phase booking confirmation page (APC cache)

## Phase 4

### Functional
* Implement restaurant profile editing
* Implement different restaurant table management (change prototype as well, see paper attachment)

### Development technics
* Data push technology (Tables dashboard for restaurants workers, when table gets booked in real-time they get push notification, may be done with AJAX)

## Phase 5

## Phase 6
* Performance and automated testing (full)
* Security and blah-blah-blah (c) Olga

## Phase 7
* Sell for $72,000,000