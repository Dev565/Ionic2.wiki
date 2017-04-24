# G00338932
# Niall Devery
# APP ID 800199d3
**Introduction**
For my app called househelper I wanted to develop a communal to do list for housemates who have trouble delegating chores. My goal was to have a multiple user set up log in and sign up features along with creating tasks.

**System Requirements**
npm install --save @ionic/storage

cordova plugin add cordova-sqlite-storage --save

**Design Methodology**
For my design I mainly used local storage to store the users username and password providing they were validated through the if statement in my .js file. To create the task I used three variables to one to be set as the default value another to be set as the user input and the last to be used as the local storage value using gets and sets. I also used a console.log to test that the variable had been saved to the local storage.

**App Usage**
The app can be used as a singular to do list for one user 

**Recommendations for future development**
I would recommend to have plug-ins ready to install with informative knowledge on how to use them as well as being proficient in typescript.

**Conclusions**
If I were to do this project again I would like to be shown more code examples of typescript and the html associated with creating an app rather than focusing on the instillation of plug-ins to have more of a foundation on which to build my project. Although typescript is similar to javascript the imports needed for the cordova plug-ins and referencing them as well as the instillation of them all was very confusing because ionic 2 had updated several times since we had began learning it making some of the resources available online outdated and useless.