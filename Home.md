# MyMovieList - CSCI 150 Fall 2018 Project

<h2>1. Introduction</h2>
<h3>1.1 Purpose</h3>
<p>MyMovieList is a web based social media platform that allows users to rate, review, and recommend movies to other users. This wiki will outline project requirements for development of this web site.</p>
<h3>1.2 Scope</h3>
<p>MyMovieList is an application for all users with a love for movies and an interest in sharing those films with their friends. Users will create an account, search for films using the Metacritic API, and score and review those films. Users will be able to recommend movies to their friends that they have not watched (e.g. have not been rated by that user), and discuss films on message boards designated for those movies.</p>
<h3>1.3 Overview</h3>
<p>This wiki is intended to cover the key aspects of this project's scope. Sections are broken down to better explain design, functionality, and software development tools used to build MyMovieList application. This wiki is intended for developers to break down priority features of this project.</p> 
<h2>2. Description</h2>
<h3>2.1 Components</h3>
There are four main components or MyMovieList: the client, server, database and Metacritic API.
<h4>2.1.1 The Client<h4>
<p>The client, or front-end, will utilize HTML 5, css3, and javascript to present a pleasant and interactive 
experience for the user.</p>
<h4>2.1.2 The Server</h4>
<p>The server is the in-between from the front-end and the database. This project will utilize PHP.</p>
<h4>2.1.3 The Database</h4>
<p>The database will be MySQL, and information will be requested from the database by PHP MySQL functions to request user data, store movie data, and store forum posts and information.</p>
<h4>2.1.4 The MetaCritic API</h4>
<p>The Metacritic API will be used to verify movie data and return critic scores, movie summaries, actor information, and MPAA ratings.</p>
<p>The API will return JSON data that would need to be parsed and made presentable on the front-end. Example of an API call will result in the following JSON:</p>
<p><code>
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
}</code></p>

<h2>3. Requirements</h2>
<h3>3.1 Main Features</h3>

_Note by John Warmerdam: I am keeping these bullet points for now, so that we can refer to them as we add the functional requirements. I'm assuming that we want the functional requirements to replace them. If we want to remove them later, we can._
* User login
* Ability to friend other users
* Pull info from Metacritic
  * (movie poster/box art, genre, MPAA rating, and total critic score)
* Add movies to a Watched List
  * Users must add score to a film before they can be save it to a Watched List
* After the user has scored and added the movie, they can recommend it to another user
* User main page will include top-rated list of watched films as well as a list of unwatched recommended film

#### 3.1.1 Functional requirement 1
ID: FR1  
Title: User registration  
Description: If a user intends to use our social media site the user must register their information, which includes a username, password, and email address.  
Rationale: So that a user can register an account for the site.  
Dependencies: None

#### 3.1.2 Functional requirement 2
ID: FR2  
Title: User login  
Description: If they have registered on the website, the user logs in by providing their email and password.  
Rationale: So that the user can use the features of the website.  
Dependencies: FR1

#### 3.1.3 Functional requirement 3
ID: FR3  
Title: Reset password  
Description: If the user has forgotten their password, then they can request a password reset. A link allowing them to do so will be sent to their registered email address.  
Rationale: So that the user can change their password if they have forgotten it.  
Dependencies: FR1

#### 3.1.4 Functional requirement 4
ID: FR4  
Title: Add friend  
Description: The user can add other users on the website to their friends list.  
Rationale: So that the user can make use of features such as recommending movies, discussing movies, etc.  
Dependencies: FR1

<h3>3.2 Additional Features</h3>

* Users can add a text review to accompany their score
* Discussion threads below reviews for friended users only
* Users can remove films from recommended lists by giving them a score
* Users friended with another can add films immediately to the recommended list

<h3>3.3 Tools and Languages</h3>

* HTML5 + CSS3
* JavaScript
* JQuery
* MySQL
* PHP
* Laravel Framework
* Github
* Metacritic Web API

<h2>4. Diagrams</h2>
<h3>4.1 Use Case Diagram</h3>

![UML Use Case](https://i.imgur.com/05RcOab.png)