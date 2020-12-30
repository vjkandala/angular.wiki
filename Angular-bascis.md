Angular Architecuture : Angular application is module in nature and collection of modules 

* Modules - export and import of other modules
* Components - Metadata(Decorator) and class(Typescript) and Template(html)
* Directives - Component,Structure(*ngIf,*ngFor) and Attribute(ngClass,ngStyle) 
* Services - Logic not related to view 
* Routers - Navigation

Structure : 

* package.json - Dependency 
* angular.json - to run angular 

Flow of Angular 

-> index.html -> main.ts(bootstrap will be picked) -> app module(bootstrap mentions component) -> app component will be rendered
