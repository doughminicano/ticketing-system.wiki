Welcome to the ticketing-system wiki!

This was made as a small project for my IT interest and for some more React practice.

Before you get started:

*** The main files will be under the main branch ***

** This was made with Vite/React **

Dependencies used:

- tailwindcss

- framer motion

- react-dom 

- axios (for fetching tickets/user from local database)

- json-server (for running local database)

1. Download code

2. To get started make sure you download everything you need

% yarn
% yarn add tailwindcss 
% yarn add framer-motion 
% yarn add react-dom 
% yarn add -g json-server

*** You can put them all on the same line as one command (ex: yarn add tailwindcss react-dom ...)

3. Open up 2 terminals in your code editor or separate cli

- Navigate to src/services and type:

% npx json-server --watch db.json --port 5000 (default port)

*** This will start your local database server
*** The API will be available at http://localhost:5000 (you can change the port to any open ports you may like)

-Navigate to ticketing-system and type:

% yarn dev

*** This will start your development server
*** The Dev server will start at (http://localhost:5173). 
*** please look at your terminal,  your localhost and port may differ ***

4. You should be able to start Enjoying the app!

*** I have a login page that does a simple verification

email = test@user.com
password = testUser123

(this can be changed in the db.json file under users)  ***




