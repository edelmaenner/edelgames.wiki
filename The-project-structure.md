This page will describe the overall structure of the project files and folders. If you want to learn how to setup the project for your own development (docker, typescript, eslint, etc.), please read this page: [The development process](https://github.com/edelmaenner/edelgames/wiki/The-development-process)

We start our Journey inside the small `app` directory. There are three subdirectories located, that each are a separate npm package that provided pa part of the whole functionality. 

## types
Let's get this out of the way right away. The `types` directory contains some typescript types, definitions and functions, that can be used in the front- and the backend. Everything here cannot have any special requirement to the backend or frontend. It is only used to share equal data structures between the two packages and prevent redundancy, following the DRY principle. 
All of its code is contained in the `src` directory and split up into `app` and `modules`. As the names suggest, the `app` stuff is used to handle basic framework actions, such as common types used by the API between the two endpoints. On the other hand, the `modules` directory contains shared types and functions used by the separate game modules.

## backend
The backend directory contains all the logic and code used to run the backend. A socket.io based API System to create, manage and handle user connections, rooms with multiple users in it and the server side code of the game modules. So looking into the `src` directory, you will see another layer of separation for `framework` and `modules`. 

### the `framework` directory
As you can guess by now, `framework` contains code for creating the general page, setting up the socket connections, etc. This alone will create all required structure to run the page on its own. 

### the `modules` directory
This directory contains all the information about the server side logic of the separate games. Each game must be registered in the `ModuleList.ts` file, so it can be loaded upon start and selected by the players. Each module must have its own directory with at least a static module definition and a module game instance class in it. For further explanation about the modules themselves, please referre to the page Create a module (TBD)

## frontend
The frontend contains a ReactJS project, that will be served to and executed by the client browser. Inside the `src` directory, we see the `framework` and the `modules` directory. As stated previously for the backend part, this also separates the basic framework logic for room display, user display and the main WebSocket Connection and module loading from the module part, that defines each module with its own contained logic and template.