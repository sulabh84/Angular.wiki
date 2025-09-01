https://www.youtube.com/watch?v=ksablkcwKB0&list=PL7JmcZV0UQtVNlr8JrjNWzLPtVMjGH_Z2&index=1
https://www.youtube.com/watch?v=cnnSVnInBgw&list=PL7JmcZV0UQtVNlr8JrjNWzLPtVMjGH_Z2&index=8

### - Initial 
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
    
### - Component 
* By default all the component are "Standalone" from angular 19 onwards
* create a folder "component"
* then open terminal and type command "ng generate component <name>" or shortcut "ng g c <name>"
* @Component - this is component decorator
* Run -> ```ng serve``` or ```ng serve --port 4209```

* How to create single file component?
 - use template inside @Component for writing html in ts file
 - user styles inside @Component for writing CSS data

### - Data Binding 
* One way data binding
  - interpolation
    - <img width="516" height="397" alt="image" src="https://github.com/user-attachments/assets/826afb3d-4b04-4d0a-b356-f905fa6a29bc" />
    - <img width="276" height="135" alt="image" src="https://github.com/user-attachments/assets/23ccd5f0-f9c4-47c0-99da-d569013e5f1d" />
  - propertyBinding
    - <img width="838" height="128" alt="image" src="https://github.com/user-attachments/assets/7be9ad9b-edf0-4168-a7a6-449f8e7d59dc" />
  - event binding
    - <img width="913" height="191" alt="image" src="https://github.com/user-attachments/assets/02331bab-eb76-49d8-9253-b381d0b1c163" />
* Two way data binding
  - using ngModel directive
  - first import the FormsModule
    - <img width="336" height="165" alt="image" src="https://github.com/user-attachments/assets/22b7ea03-af37-49be-84e9-cc6159c9cdfb" />
  - Map the field to tag
    - <img width="355" height="210" alt="image" src="https://github.com/user-attachments/assets/9a9682bf-12c7-45d9-a15f-ab42b74aa8c3" />

* Install the Bootstrap 
  - go to npmjs.com
  - search for bootstrap
  - it will show the command to install bootstrap
    + npm i bootstrap
    + this command will install the bootstrap and add new entry in package.json
    + add the link of bootstrap in angular.json inside "styles" array
    + folder will be like "./node_modules/bootstrap/dist/css/bootstrap.min.css"
    + whenver made changes to angular.json then restart the application
### - Structural Directives 
* first import NgIf then use it
  - <img width="829" height="332" alt="image" src="https://github.com/user-attachments/assets/d55aa0ad-d956-4277-abd9-1ccbf3ba8b56" />
  - <img width="866" height="381" alt="image" src="https://github.com/user-attachments/assets/3098d46a-21d2-486f-b88b-fd53cb4fe098" />
* first import NgFor then use it
  - <img width="908" height="266" alt="image" src="https://github.com/user-attachments/assets/1438ad45-420a-42e2-b53c-c69a6d89b4fa" />
  - <img width="915" height="209" alt="image" src="https://github.com/user-attachments/assets/735ffea6-df3d-4198-aa39-1da7db932c41" />
  - <img width="892" height="288" alt="image" src="https://github.com/user-attachments/assets/b899843b-a0f7-4ed6-bd8b-d5ba6b023dc2" />
### - Attribute Directives 
* NgClass
  - first import NgClass or CommonModule then use
  - <img width="874" height="235" alt="image" src="https://github.com/user-attachments/assets/7251ae54-211a-4c03-ba8a-8138562656d2" />
  - <img width="925" height="287" alt="image" src="https://github.com/user-attachments/assets/59493a60-5779-455b-8e9c-e08691073ecb" />
  - <img width="914" height="299" alt="image" src="https://github.com/user-attachments/assets/573a197c-33f4-464a-a33e-58c538476907" />
  - <img width="924" height="395" alt="image" src="https://github.com/user-attachments/assets/baf87f97-211e-4ac7-b92d-f6749f85caf9" />
* NgStyle
  - <img width="910" height="256" alt="image" src="https://github.com/user-attachments/assets/3dda158a-33e8-42c3-8f86-bc56836b86ef" />
  - <img width="910" height="288" alt="image" src="https://github.com/user-attachments/assets/439d8895-fbeb-480c-922f-01d593f2acfe" />
  - <img width="924" height="322" alt="image" src="https://github.com/user-attachments/assets/0f0e9fa4-2452-43f0-9272-ccb650554015" />
### - Control Flow statement 
* Angular 17 version, we got these
* nothing needs to import for these, these are available by default to use
* @If
  - <img width="916" height="381" alt="image" src="https://github.com/user-attachments/assets/81e6f34e-b0f0-4ac7-bc78-e68c9d78c96c" />
  - <img width="929" height="412" alt="image" src="https://github.com/user-attachments/assets/c8799d15-5064-4eb1-9300-f5fb84023235" />
  - <img width="914" height="420" alt="image" src="https://github.com/user-attachments/assets/d96fefca-ae87-46de-af4f-ad801e83cf70" />
  - <img width="320" height="182" alt="image" src="https://github.com/user-attachments/assets/6c26175c-bef3-498c-9fce-bd15cb6564ac" />
* @For
  - <img width="910" height="415" alt="image" src="https://github.com/user-attachments/assets/96ff8087-d939-44c9-8ecc-ce87663e8501" />
  - <img width="919" height="427" alt="image" src="https://github.com/user-attachments/assets/63e05a57-0c42-4000-a8a4-fe62efe829fb" />
* Question: do we use *Ngif/*NgFor or @If/@For?
* Ans: we need to use @If/@For because nothing is needed to be imported
### - Signal 
* Angular team moving for "Zoneless". nothing to be rerendered but till 19, its a excremental feature
* Signal is used to check if some value is changed
* <img width="819" height="266" alt="image" src="https://github.com/user-attachments/assets/66a4fdb8-14ee-49c5-895c-672db85c582c" />
* <img width="903" height="367" alt="image" src="https://github.com/user-attachments/assets/32f5d292-be3f-45e6-90f5-75681f7f88ac" />
* disable changeDetection, so changes will be reflected to UI
  - <img width="898" height="385" alt="image" src="https://github.com/user-attachments/assets/487321f8-6466-44d1-a0bd-090ae75f6844" />
  - Signal can reflect the value change
  - <img width="841" height="404" alt="image" src="https://github.com/user-attachments/assets/1d5675e6-3e5b-4aa3-9662-7c109020ea45" />
  - <img width="911" height="399" alt="image" src="https://github.com/user-attachments/assets/9c3f76a2-ffd6-4128-91c0-45de46fc4dda" />
### - Linked Signal (New in Angular 19) 
### - Routing
### - Template Form and Validation
### - Reactive Form and Validation
### - Get Api Call Integration
* <img width="401" height="275" alt="image" src="https://github.com/user-attachments/assets/cc58234c-6308-47b2-a043-83e687f78c19" />
* First add provideHttpClient
  - <img width="548" height="224" alt="image" src="https://github.com/user-attachments/assets/fac11e2a-7b82-427d-a566-3ee32e73fef4" />
* <img width="914" height="418" alt="image" src="https://github.com/user-attachments/assets/725bfd5f-3943-49f4-ae29-a30949c4d1ac" />
* <img width="1321" height="544" alt="image" src="https://github.com/user-attachments/assets/44ace183-5d0b-49c6-99be-0b029b355a5f" />
### - Post Api Call Integration
* Either use Constructor or inject to inject HttpClient object
  - <img width="700" height="364" alt="image" src="https://github.com/user-attachments/assets/b4e7557f-cb0d-4ec5-ad72-b9f9fb712ebc" />
* <img width="1038" height="246" alt="image" src="https://github.com/user-attachments/assets/93124610-7901-4397-b48e-88f384006ec5" />
* <img width="1060" height="396" alt="image" src="https://github.com/user-attachments/assets/69d6e276-cc65-4b82-ba87-650e81024cba" />
### - Put Api Call Integration
### - Delete Api Call Integration
### - Resouce Api in Angular (New in Angular 19)
### - Put Api Call Integration
### - Life Cycle Events of Component in Angular
* these are the functions in Component that are automatically get called
* <img width="940" height="593" alt="image" src="https://github.com/user-attachments/assets/47c513dc-c161-4fbf-814a-6db8e722438c" />
* By default Constructor will be executed first then life cycle events
* <img width="1012" height="548" alt="image" src="https://github.com/user-attachments/assets/7994b9e2-7f1b-4dfa-b90f-d3a33ed50271" />
* <img width="196" height="168" alt="image" src="https://github.com/user-attachments/assets/128949b6-ac48-4bdd-9076-5f666cba16cd" />
* ngOnInit() - on initialization of the component. Usually we write Api calls
* ngAfterContentInit() -  after external content like images load started
* ngAfterContentChecked() - after external content fully loaded
* ngAfterViewInit() - after any child component view started
* ngAfterViewChecked() - after all child component view is done and checked
* ngOnDestroy() - When Component is going to destroy. Triggered when other component is loaded
* <img width="1094" height="290" alt="image" src="https://github.com/user-attachments/assets/9ddadb74-bffe-4fe8-b392-b0d37c599ba2" />
* ngAfterViewInit() can be used to see performance like how much time component took to load
  - <img width="550" height="124" alt="image" src="https://github.com/user-attachments/assets/4ceb71bc-9839-4d37-a400-918e22ddeaa1" />
### - Pipe in Angular
