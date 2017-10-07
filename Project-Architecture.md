# Overview

## Application Structure
![Overview](https://i.imgur.com/TJuLRgr.jpg)

The application is structured such that there are 2 main components: the client and the server. The client handles all interactions with the server API and when deployed, it is built and served statically to the user. The server handles all backend logic and api calls made to it.

## Server Diagram

![Server Diagram](https://i.imgur.com/ivNqplQ.jpg)

The server is based on Node.js and Express.js and handles all backend logic (specifically Model and Controller logic). When in production, this interacts with and serves the Client static build.

## Client Diagram

![Client Diagram](https://i.imgur.com/Yjku4tb.jpg)

The client is based on React.js and runs it's own server when in development, however in production, a static build is created (`npm run build`) and is served to the server in that way.

# Detailed Breakdown

## Root

## Client

## Project