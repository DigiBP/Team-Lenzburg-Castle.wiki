We web interface for the customers is realized with the Javascript framework [Angular](https://angular.io/). To provide a modern look and feel we used the [Material](https://material.angular.io/) by Google. The application is hosted on Firebase Hostings service.

<img src="https://angular.io/assets/images/logos/angular/angular.svg" width="60">
<img src="https://www.gstatic.com/devrel-devsite/prod/veaa02889f0c07424beaa31d9bac1e874b6464e7ed7987fde4c94a59ace9487fa/firebase/images/lockup.png?dcb_=0.29748370159224535">
<br>
An Angular application is structured into components, which exists out of and HTML, CSS and a Javascript file. Angular can bind HTML elements to a Javascript variable, to change them dynamically. This makes Angular and other comparable frameworks like Vue.js and React powerful and highly interesting.<br>

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/ComponentStruktur.png">

Another important element of Angular are the services. Services are component independent. They can be used to offer general functions like REST connectors to all components or store data.

# The application

You can find the code of our Angular Application on github: https://github.com/paedae93/DigiBP-Lenzburg

The idea was to develop a slave application, which contains no process logic at all. The application exists out of a group of single-page apps which are called components in Angular. 
## The router
Angular provides a router, that manages the url routing to specific components. The components can be access by any route. 
<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Routes.png">

This mechanic made it possible, that the app doesn't need to have any process knowledge implemented. DigiPharm gets by the camunda REST Api the actual task. The task ID is the url route to the specific component. That means, each process task has its own single-page app. There is a wildcard route and component, which will be used if the task hasn't been implemented. It just shows the rendered form provided by Camunda. The only disadvantage at the moment is, that the this single-page app doesn't load any data to show it the user. It just collects data. There is not form validation like for the other components.

## Camunda REST API

As all single-page apps need to communicate with Camundas REST API we have implemented a camundaRestService. This service implements several REST API calls to the Camunda process engine. The single-page Apps don't have any idea about the calls itself. They just call the REST API Service function and react on the result success or error.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/CamundaRestService.png" width="50%">

By implementing the application as a slave, it is guaranteed, that the application has no different flow as the process is designed. The big advantage is, that process could change any time and the application still would work. 

# Outlook 

Further investigate and testing showed, it would be even possible to make a more generic application, which would load data and show it to the user, like dropdown input fields.