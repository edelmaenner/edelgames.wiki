This page will describe the development setup, process and coding styles. For a description on how the create a module, please referre to the page Create a module (TBD)

## Initial setup
The project comes bundled with a docker setup for easy use on every platform. Alternatively, you can use a locale NodeJS and npm installation. In every case, make sure you are on the current develop branch before continuing, or otherwise you might have an old version of the setup.

### Docker compose setup
To start your local development with the docker compose, make sure to have docker with docker compose installed on your system. Now execute the following commands in the project root directory:
- `docker compose up -d`
This will actually do all the work for you, so you can instantly open `localhost:3000` in your browser and see the results

### Locale nodeJS setup
For this you need to have a global nodeJS and npm installation on your system. Also we do not recommend using windows directly, but either WSL or a unix system. Run the following commands in separate shells from the root directory, as the last two commands will start the development servers for frontend and backend and do not stop by themselves
- `cd app/types && npm run build`
- `cd app/frontend && npm install && npm run dev`
- `cd app/backend && npm install && npm run dev`
Now you can access the frontend in your browser by opening `localhost:3000`.
_Hint: You could run the commands in one shell by using: `(cd app/frontend && npm install && npm run dev) & (cd app/backend && npm install && npm run dev)`, but this will result in a chaotic mixed output and harder to stop processes, as one will run in the background. So the separation is recommended_

### Development
Configuration for some tools is already included in the files. E.g. eslint and prettier are implemented by default and will check the code on every run/change.
The project uses nodemon to automatically update the backend server, if you change anything in the files. The same goes for ReactJS, that uses the buildin auto updater. So all you have to do is change the files and wait for the frontend to update. There are some coding standards, that will be listed below. Please follow these to ensure consistent code.

### Coding standards
- Use Classes where ever possible: Even React Components should be made as class Components to ensure the correct autoloading and consistent layouts
- When creating a module in the front- or backend, the Game-API should be used, instead of building your own connection solution
- When creating a new component in the frontend, create and place your scss file right next to ist (MyFirstComponent.tsx -> MyFirstComponent.scss)
- Using enums, write the keys in SCREAMING_SNAKE_CASE and the values in normal snake_case
- Components Props and State should be defined by an interface called IProps or IState accordingly