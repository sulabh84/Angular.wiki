https://www.youtube.com/watch?v=ksablkcwKB0&list=PL7JmcZV0UQtVNlr8JrjNWzLPtVMjGH_Z2&index=1

### ------------------------- Initial ------------------------
* Install nodeJs
* Install agnular Cli
  - "npm install -g @angular/cli"
  - Check after install -> "ng v"
* Create a project
  - ```ng new <project_name>```
  - CSS - select press enter
  - Server side rendering - N since we dont need it as of now
* Check package on npmjs.com
  - like latest version, who developed it
* Files:
  - package.json - it has all the package related information
  - angular.json - it has all the configuration of the angular application
  	- It points to the the main file as index.html
  	  - And index.html has a tag called ```<app-root>```
  - It also has main.ts file
        - it is starting point of our application
    
### ------------------------- Component ------------------------
By default all the component are "Standalone" from angular 19 onwards
create a folder "component"
then open terminal and type command "ng generate component <name>" or shortcut "ng g c <name>"
@Component - this is component decorator
Run -> "ng serve"

How to create single file component?
 use template inside @Component for writing html in ts file
 user styles inside @Component for writing CSS data

### ------------------------- Data Binding ---------------------
* One way data binding
  - interpolation
  - propertyBinding
  - event binding
* Two way data binding
  - using ngModel directive
  
* Install the Bootstrap 
  - go to npmjs.com
  - search for bootstrap
  - it will show the command to install bootstrap
    + npm i bootstrap
    + this command will install the bootstrap and add new entry in package.json
    + add the link of bootstrap in angular.json inside "styles" array
    + folder will be like "./node_modules/bootstrap/dist/css/bootstrap.min.css"
    + whenver made changes to angular.json then restart the application
  - 