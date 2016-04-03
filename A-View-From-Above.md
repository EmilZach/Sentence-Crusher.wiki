A view from above is all about high-level design choices. 

In the Intro, Sentence Crusher was described as a game which posts player scores to a web server, and allows anyone to view game rankings using a browser. The diagram below illustrates the basic set up.

![Server Client Diagram](https://github.com/EmilZach/Sentence-Crusher/blob/master/Images/SentenceCrusherServerClientDiagram.jpg)

Figure 1. Server client diagram

Sentence Crusher can be run as a stand-alone game, but, in order to record and store player scores, the game has to connect and post scores to the web server. This choice was made to simplify the design. Another possibility that can be considered further down the line is to allow the game to store player scores locally and then synchronise local data with data stored on the web server.
