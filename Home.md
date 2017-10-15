# Welcome to the uni-bites wiki!
This is a technical wiki for the uni-bites application, it describes the technologies, how they are used and how to implement specific features.

ClientSide
 * TypeScript
 * Angular
 * Bootstrap
 * FontAwesome

ServerSide [RestApi]
 * TypeScript
 * NodeJS
 * MongoDB
 * Mongoose
 * ExpressJS [RESTApi/Routing]

This project uses the [MEAN stack](https://en.wikipedia.org/wiki/MEAN_(software_bundle)):
* [**M**ongoose.js](http://www.mongoosejs.com) ([MongoDB](https://www.mongodb.com)): database
* [**E**xpress.js](http://expressjs.com): backend framework
* [**A**ngular 2+](https://angular.io): frontend framework
* [**N**ode.js](https://nodejs.org): runtime environment

Other tools and technologies used:
* [Angular CLI](https://cli.angular.io): frontend scaffolding
* [Bootstrap](http://www.getbootstrap.com): layout and styles
* [Font Awesome](http://fontawesome.io): icons
* [JSON Web Token](https://jwt.io): user authentication
* [Angular 2 JWT](https://github.com/auth0/angular2-jwt): JWT helper for Angular
* [Bcrypt.js](https://github.com/dcodeIO/bcrypt.js): password encryption

## Application
The uni-bites application is based on typescript sample application available at https://github.com/DavideViolante/Angular-Full-Stack, more information on the technologies used are available on the repo page.

The source application shows how to perform all basic crud functionality using mongoose on the server side. It is split into a client part and a server part, each of these has to be compiled from typescript into javascript to run the application.

#### Application Setup
Clone the repository
```
git clone https://github.com/dirty-bits/uni-bites
```
Install angular-cli and typescript globally so that they are on the command-line (``tsc`` and ``ng`` are available in a command prompt).
```
npm install -g @angular/cli
npm install -g typescript
```
Use npm to install the required modules, ``cd`` into the uni-bites directory and run:
```
npm install
```
Run the application
```
npm run dev
```

# TODO
 * Database setup
 * RestApi
 * Adding a new component

