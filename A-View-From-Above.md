A view from above is all about high-level design choices. 

In 'A Very Short Introduction', Sentence-Crusher was described as a game which posts player scores to a web server, and allows anyone to view game rankings using a browser. The diagram below illustrates the basic set up.

![Server Client Diagram](https://github.com/EmilZach/Sentence-Crusher/blob/master/Images/SentenceCrusherServerClientDiagram.jpg)

Figure 1. Server client diagram

It should be noted that Sentence-Crusher can be run off-line as a stand-alone game, but, in order to save player scores, the game has to be connected to the web server. This choice was made to simplify the design. In further development, it may be possible to allow the game to save player scores locally and then synchronise local data later with data stored on the web server. This will allow a player to play off-line and still have scores saved on the web server.

## 1. The Game

### 1.1 About the Game

* Sentence-Crusher is a game that tests typing skills.
* Points are deducted for typos.
* Points are also deducted for the length of time taken to complete the task.
* Scores are saved to a web server. 

### 1.2 Pseudo Code



### 1.3 Flow Chart



## 2. The Web Server

### 2.0.1 About the Web Server

* Scores are received from a game client.
* Scores are saved in data storage.
* Scores are retrieved from data storage and rendered for viewing in HTML webpages.

### 2.0.2 HTML Webpage Views

* Sorted list of top 10 scores in descending order
* Sorted list of top 100 scores in descending order
* Sorted list of all scores in descending order
* Sorted list of scores for a particular player

### 2.0.3 Pseudo Code



### 2.0.4 Flow Chart



### 2.1 The App Server

An explanation of the app server. Pseudo code. Flow chart.

### 2.2 The Data Storage

An explanation of the data storage. Pseudo code. Flow chart.