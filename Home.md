# MyMovieList - CSCI 150 Fall 2018 Project

## 1. Introduction
### 1.1 Purpose
MyMovieList is a web based social media platform that allows users to rate, review, and recommend movies to other users. This wiki will outline project requirements for development of this web site.

### 1.2 Scope
MyMovieList is an application for all users with a love for movies and an interest in sharing those films with their friends. Users will create an account, search for films using The Movie Database API, and score and review those films. Users will be able to recommend movies to their friends that they have not watched (e.g. have not been rated by that user), and discuss films on message boards designated for those movies.

### 1.3 Overview
This wiki is intended to cover the key aspects of this project's scope. Sections are broken down to better explain design, functionality, and software development tools used to build MyMovieList application. This wiki is intended for developers to break down priority features of this project.

## 2. Description
### 2.1 Components
There are four main components or MyMovieList: the client, server, database and The Movie Database API.

#### 2.1.1 The Client
The client, or front-end, will utilize HTML 5, CSS 3, and JavaScript to present a pleasant and interactive 
experience for the user.

#### 2.1.2 The Server
The server is the in-between from the front-end and the database. This project will utilize PHP.

#### 2.1.3 The Database
The database will be MySQL, and information will be requested from the database by PHP MySQL functions to request user data, store movie data, and store forum posts and information.

#### 2.1.4 The MetaCritic API
The Metacritic API will be used to verify movie data and return critic scores, movie summaries, actor information, and MPAA ratings.

The API will return JSON data that would need to be parsed and made presentable on the front-end. Example of an API call will result in the following JSON:

```json
{
"result": {
"name": "Star Trek Into Darkness",
"score": "72",
"genre": [
  "Action",
  "Adventure",
  "Sci-Fi",
  "Thriller"
],
"thumbnail": "http://static.metacritic.com/images/products/movies/4/c7350d7a54a3301ee5c3d218df59ad45-98.jpg",
"userscore": 7.8,
"summary": "After the crew of the Enterprise find an unstoppable force of terror from within their own organization, Captain Kirk leads a manhunt to a war-zone world to capture a one man weapon of mass destruction.",
"runtime": "132 min",
"director": "J.J. Abrams",
"cast": "Benedict Cumberbatch, Chris Pine, Zachary Quinto, Zoe Saldana",
"rating": "PG-13",
"rlsdate": "2013-05-15",
"url": "http://www.metacritic.com/movie/star-trek-into-darkness"
  }
}
```

## 3. Requirements
### 3.1 Main Features

_Note by John Warmerdam: I am keeping these bullet points for now, so that we can refer to them as we add the functional requirements. I'm assuming that we want the functional requirements to replace them. If we want to remove them later, we can._

* User login
* Ability to friend other users
* Pull info from TMDb
  * (movie poster/box art, genre, MPAA rating, and total critic score)
* Add movies to a Watched List
  * Users must add score to a film before they can be save it to a Watched List
* After the user has scored and added the movie, they can recommend it to another user
* User main page will include top-rated list of watched films as well as a list of unwatched recommended film

#### 3.1.1 Functional requirement 1
ID: FR1\
Title: User registration\
Description: If a user intends to use our social media site the user must register their information, which includes a username, password, and email address.\
Rationale: So that a user can register an account for the site.\
Dependencies: None

#### 3.1.2 Functional requirement 2
ID: FR2\
Title: User login\
Description: If they have registered on the website, the user logs in by providing their email and password.\
Rationale: So that the user can use the features of the website.\
Dependencies: FR1

#### 3.1.3 Functional requirement 3
ID: FR3\
Title: Reset password\
Description: If the user has forgotten their password, then they can request a password reset. A link allowing them to do so will be sent to their registered email address.\
Rationale: So that the user can change their password if they have forgotten it.\
Dependencies: FR1

#### 3.1.4 Functional requirement 4
ID: FR4\
Title: Add friend\
Description: The user can add other users on the website to their friends list.\
Rationale: So that the user can make use of features such as recommending movies, discussing movies, etc.\
Dependencies: FR2

#### 3.1.5 Functional requirement 5
ID: FR5\
Title: Search, add, and rate movie\
Description: User can search the movie they like through the movie database. User can add that movie to their list and rate that movie.\
Rationale: So that they will have a list of their movies and they have their own score of those movie\
Dependencies: FR2

#### 3.1.6 Functional requirement 6
ID: FR6\
Title: Recommend movies\
Description: User can add movies as recommendations to other users' unwatched list.\
Rationale: So that the user can recommend movies that they have watched and rated to other users.\
Dependencies: FR2, FR5

#### 3.1.7 Functional requirement 7
ID: FR7\
Title: View movie message boards\
Description: User can visit the message boards and read posts from other users.\
Rationale: So that the user can read and participate in the MyMovieList community.\
Dependencies: FR2

#### 3.1.8 Functional requirement 8
ID: FR8\
Title: Post in message boards\
Description: User can post their own posts on the message board for other users to see.\
Rationale: So that the user can communicate and discuss movie recommendations with friends and other users.\
Dependencies: FR2, FR7

### 3.2 Additional Features

* Users can add a text review to accompany their score
* Discussion threads below reviews for friended users only
* Users can remove films from recommended lists by giving them a score
* Users friended with another can add films immediately to the recommended list

### 3.3 Tools and Languages

* HTML5 + CSS3
* JavaScript
* JQuery
* MySQL
* PHP
* Laravel Framework
* Github
* The Movie Database Web API

## 4. Diagrams
### 4.1 Use Case Diagram

![UML Use Case](https://i.imgur.com/iTpAMBB.jpg)

### 4.2 Wireframe

![Wire Frame](https://i.imgur.com/JiB8aVL.png)