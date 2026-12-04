# 02. Create React Project
There are two methods to to create a react project 
1. **Basic Method:** Using npx.cmd create-react-app <-project name->
2. **Vite Method:** using npm create vit@latest 

## Basic Method
* ### package.json is your starting point
1. __Basic information__ <br>
name of the project <br> 
version of the project <br>
and all it's dependencies <br>
2. __scripts__ <br>
all the information and commands about operations for the project <br>
start <br>
build  <br>
test <br>
eject <br>
3. __eslintConfig__ <br>
error like red lines 
4. __browserslist__ 

* ### Run your project
1. start the terminal 
2. ls command
3. npm run start
4. your project will appear in  browser 
5. view page source 

### Build for production 
1. npm run build 
2. create a build folder that contain all html , css and js files you build with react
3. this build folder goes to production 


## Vite React
* ### Install React project using Vite
1. npm create vite@latest
2. y
3. Project name : <-Name->
4. Select a framework: React
5. Select a variant: JavaScript
6. Which linter to use? : ESLint
7. Add Vite DevTools? : no
8. Install with npm and start now? : yes
<br>
⭐ if node_module folder missing use this write this command in terminal npm i(short form of install )

* ### Start react project with vite 
1. nmp run dev

## Edit basic react project
* **package.json:** Contains name of the project , version of the project and all it's dependencies , all the information and commands about operations for the project
1. Nothing to change here

* **README.md:** basic content of the project . You should update the md file along with the project. Also you can use pre build templates. 

* **src:** It's the source folder. Most of the time you will do work in this folder.
1. First of all we delete all the unimportant files and make a clear workflow.   
2. delete setupTest.js
3. delete reportWebVitals.js 
4. delete logo.svg
5. delete App.test.js
6. delete App.css
7. delete index.css file for starting you can add it later 
8. now there is only two files in the src folder . App.js and index.js 

* **index.js inside src:**
1. remove all the comments
2. remove import reportWebVitals 
3. remove import index.css

* **App.js inside src:**
1. remover import logo
2. remove import App.css
3. remove div inside function App()

## Edit Vite React Project
* **src:** similar like basic react project. It's the source folder. Most of the time you will do work in this folder. 
1. First of all we delete all the unimportant files and make a clear workflow. 
2. delete assets
3. delete App.css
4. delete index.css 
5. now there is only two files in the src folder . App.jsx and main.jsx

* **App.jsx inside src:** 
1. remove {useState}
2. remove reactLogo 
3. remove viteLogo
4. remove ./App.css
5. remove all staff from return inside function App()
6. add a H1
7. npm run dev            