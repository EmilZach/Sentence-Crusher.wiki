A view from above is all about high-level design choices. 

In 'A Very Short Introduction', Sentence-Crusher was described as a game which posts player scores to a web server, and allows anyone to view game rankings using a browser. The diagram below illustrates the basic set up.

![Server Client Diagram](https://github.com/EmilZach/Sentence-Crusher/blob/master/Images/SentenceCrusherServerClientDiagram.jpg)

Figure 1. Server client diagram

It should be noted that Sentence-Crusher can be run off-line as a stand-alone game, but, in order to record and store player scores, the game has to be connected to the web server. This choice was made to simplify the design. In further development, it may be possible to allow the game to store player scores locally and then synchronise local data later with data stored on the web server. This will allow a player to play off-line and still have scores recorded on the web server.

## 1. The Game

An explanation of the game. Pseudo code. Flow chart.

## 2. The Web Server

An explanation of the server. Pseudo code. Flow chart.

### 2.1 The App Server

An explanation of the app server. Pseudo code. Flow chart.

### 2.2 The Data Storage

An explanation of the data storage. Pseudo code. Flow chart.