Lab Documentation:

Adding a Component to an Angular Application:  
1.	Create an events application using command – ng new events-app
2.	Cleanup default index.html, and app-component.ts files

Update index.html:
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>EventsApp</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body style="background:lightsteelblue; margin: 27px;">
  <app-root></app-root>
</body>
</html>

3.	Create a new component call events-list using command ng g component events-list
4.	Make changes to events-list-commponent html to below code:x
<div>
  <h1>Upcoming Angular training events</h1>
</div>

5.	Update app-component.html to 
<app-events-list></app-events-list>

6.	Notice the new component is being displayed now.
7.	Now let’s add some data for the component in events-list component.ts: 
  export class EventsListComponent implements OnInit {
  event = {
    id: 1,
    name: 'Angular Learning Session',
    date: '12/19/2017',
    time: '12:00 pm',
    duration: '1 hour',
    imageUrl: '/app/assets/angular.png',
    location: {
      address: '50 Prospect Street',
      city: 'Hartford',
      country: 'USA'
    }
  }

  constructor() { }

  ngOnInit() {
  }

}

8.	Add below code to event-list-component.html
<div>
  <h1>Upcoming Angular training events</h1>
  <hr/>
  <div class="well hoverwell thumbnail">
    <h2>{{event.name}}</h2>
    <div>Date: {{event.date}}</div>
    <div>Time: {{event.time}}</div>
    <div>Duration: {{event.duration}}</div>
    <div>
      <span>Location: {{event.location.address}}</span>
      <span>&nbsp;</span>
      <span>{{event.location.city}},{{event.location.country}}</span>
    </div>
  </div>
</div>

9.	To add some bootstrapping : Install Bootstrap by adding below commad in command prompt
npm install --save bootstrap

10.	After inside angular-cli.json (inside project root folder) find styles and add a bootstrap css like this:
"styles": [
   "../node_modules/bootstrap/dist/css/bootstrap.min.css",
   "styles.css"
],

11.	Your first component I ready to serve with styling and data binding.
 
Communication with Child Component
Let’s create another component called thumbnail component which will encapsulate individual sessions which can be shown as multiple child components shown dynamically
1.	Add the new component by copying it and entering in VS Terminal or command Prompt:
ng g component event-thumbnail
2.	Move HTML which Depicts Training Session to the event.thumbail.component.html
<div class="well hoverwell thumbnail">
    <h2>{{event.name}}</h2>
    <div>Date: {{event.date}}</div>
    <div>Time: {{event.time}}</div>
    <div>Duration: {{event.duration}}</div>
    <div>
      <span>Location: {{event.location.address}}</span>
      <span>&nbsp;</span>
      <span>{{event.location.city}},{{event.location.country}}</span>
    </div>
  </div>

3.	Now the question is this new component is tied to event object, how it will get the data to be bound to. So now update event.thumbnail.component.ts as: 

import { Component, Input} from '@angular/core';

@Component({
  selector: 'app-event-thumbnail',
  templateUrl: './event-thumbnail.component.html',
  styleUrls: ['./event-thumbnail.component.css']
})
export class EventThumbnailComponent {
  @Input () event: any;
  constructor() { }
}


4.	But now how the parent component gets the child component and pass in data to its child component. Let’s update the parent component which is events-list component 
<div>
  <h1>Upcoming Angular training events</h1>
  <hr/>
  <app-event-thumbnail [event] = "event1"></app-event-thumbnail>
</div>

5.	Now the model data which is event1 is set with the same name in parent component.ts and [event] is the data property which should match the child components Input parameter. 
event1 = {
    id: 1,
    name: 'Angular Learning Session',
    date: '12/19/2017',
    time: '12:00 pm',
    duration: '1 hour',
    imageUrl: '/app/assets/angular.png',
    location: {
      address: '50 Prospect Street',
      city: 'Hartford',
      country: 'USA'
    }
  }
 
6.	Now run the application again, and it should run as it is with a difference at this point of time that a child component has been created, 
 

Communicating with Parent Component
So far we have seen how to communicate with parent component and now lets look how to pass data from child to parent component
@Input – Input parameter is used when constructing a child component in order to give child component its data
@Output – Output parameters is quite often used in response to some event on child component so that the parent get some information like when a click happens on a child component.
1.	Let’s Add a button on the child component event-thumbnail.component.html
<button class="btn btn-primary" (click)="handleClickChild()">Submit!</button>

2.	Add event handler in child component event-thumbnail.component.ts
handleClickChild(){
    console.log('button clicked');
  }

3.	Now let’s pass data from child to Parent. Add below code in event-thumbnail.component.ts
import { Component, Input, Output, EventEmitter} from '@angular/core';

@Component({
  selector: 'app-event-thumbnail',
  templateUrl: './event-thumbnail.component.html',
  styleUrls: ['./event-thumbnail.component.css']
})
export class EventThumbnailComponent {
  @Input () event: any;
  @Output () eventClick = new EventEmitter()
  constructor() { }
  handleClickChild(){
    this.eventClick.emit(this.event.name);
  }
}
4.	Lets make changes to Parent components to receive this data :
5.	Changes to events-list.component.html
<app-event-thumbnail [event] = "event1" (eventClick)= "handleEventClicked($event)"></app-event-thumbnail>

6.	Add handleEventClicked in events-list.component.ts
handleEventClicked(data){
    console.log('recieved data from child:', data);
  }

7.	Observe the log when you click on button in child component. 
 

8.	Lets clean up the code which we added for Output variable 


Using Template Variables to interact with Child components: 

So far we have looked at talking between parent and child components using Input and Output properties. There is one more way we can use to access public properties and methods of a child component which can be useful for various purposes.
This approach can be used to  call methods on a child component or to bind data on child component.
We can accomplish this using template reference variables 

1.	Add the reference variable on parent component event-list.commponent.html like below
<app-event-thumbnail #thumbnail [event] = "event1"></app-event-thumbnail>

2.	Add a public method on child component events-thumbnail.component.ts which you want to access from parent component:
logParentCall(){
    console.log("Parent used template reference variable")
  }

3.	Call the child components public method from Parent Component: Add following code in event-list.commponent.html
<button class="btn btn-primary" (click)="thumbnail.logParentCall()">Submit!</button>

4.	Run the application and click on button to observe the log.
5.	Now you can also use template variables for binding on parent component by using public property of a child component. Lets add a Public Property on child component “events-thumbnail.component.ts”
someProperty: any = "child component"

6.	Add the binding to the parent component html. Add below code in event-list.component.html 
<h3>{{thumbnail.someProperty}}</h3>

7.	Observe the Application:
  
8.	Lets clean up the code which we added for template variables 

Styling Components and Encapsulation.
Angular takes care of encapsulating css in individual components where it introduces namespacing with styles with each components. 
1.	Lets add a class with same name in parent and child component with different color
2.	event-list.commponent.css
.well {color:Green}
3.	events-thumbnail.component.ts
.well {color:red}
4.	Observe application:
 

Adding a Site header: 

Just to demonstrate that app component is not different than other component, lets add siteheader with navigation element. Eventually when we add routing to our application this component will be replaced with router outlet component. When we navigate around the site this component will be used to vaigate between different component tree. 

1.	Add a component using command prompt: 
ng g component event-nav
2.	Add below code in events.nav.component.html
<div class="navbar navbar-default">
    <div class="container-fluid">
      <div class="navbar-header">
        <a class="navbar-brand" >Angular Training Events</a>
      </div>
  
      <div class="collapse navbar-collapse">
        <ul class="nav navbar-nav">
          <li>
            <a >All Events</a>
          </li>
          <li><a href="">Create Event</a></li>
          <li class="dropdown">
            <a href="#" class="dropdown-toggle" data-toggle="dropdown" >
              Events
              <span class="caret"></span>
            </a>
            <ul class="dropdown-menu">
              <li >
                <a href="">Angular Training</a>
              </li>
            </ul>
          </li>
        </ul>
        <div class="navbar-header navbar-right">
          <ul class="nav navbar-nav">
            <li>
              <a>Welcome Bipul</a>
            </li>
          </ul>
        </div>
        <form id="searchForm"  class="navbar-form navbar-right"  >
          <div class="form-group">
            <input type="text" class="form-control" placeholder="Search Sessions" >
          </div>
          <button class="btn btn-default" >
            Search
          </button>
        </form>
      </div>
    </div>
  </div>

3.	Add following code in CSS of the nav component:
.nav.navbar-nav {font-size: 15px}
#searchForm {margin-right: 150px}
@media (max-width: 1200px) {#searchForm {display:none}}

4.	Add the siteheader in app.component.html
<app-event-nav></app-event-nav>

5.	Run the application see below changes: 
 




EXPLORING THE ANGULAR TEMPLATE SYNTAX

Repeating Data with ngFOR

1.	So far we have contructed the application above and made it ready so that we can display multiple events in the application. Copy below events array object into the parent component events-list.component.ts. IN normal scenario this data will come from services.

events = [
    {
      id: 1,
      name: 'Angular Learning Session',
      date: '12/19/2017',
      time: '12:00 pm',
      price: 100,
      imageUrl: '/app/assets/angular.png',
      location: {
        address: '50 Prospect Street',
        city: 'Hartford',
        country: 'USA'
      },
      sessions: [
        {
          id: 1,
          name: "Introduction, Platform Overview and Architecture",
          presenter: "Ajith and Bipul",
          duration: 1,
          level: "Intermediate",
          abstract: `Learn all basic concepts of Angular with Angular Architecture.
          Basic Concepts on Component, Binding, Dependency Injection etc`,
          voters: ['bradgreen', 'igorminar', 'martinfowler']
        },
        {
          id: 2,
          name: "Understanding Angular CLI ",
          presenter: "Janny and Bipul",
          duration: 1,
          level: "Intermediate",
          abstract: `We all will know about setting up Angular Application.
          Using Angular CLI command for various operations on Angular Application`,
          voters: ['johnpapa', 'bradgreen', 'igorminar', 'martinfowler']
        },
        {
          id: 3,
          name: "Components, Templates, Services",
          presenter: "Bipul Kumar",
          duration: 1,
          level: "Intermediate",
          abstract: `Deepdive into Angular Application Component Structure and 
          Hierarchy, Interpolation, Expression, Events, Statements, Services`,
          voters: []
        },
        {
          id: 4,
          name: "TypeScript Overview, VS Code, Commands",
          presenter: "Ashok Deviah",
          duration: 2,
          level: "Advanced",
          abstract: `Deepdive into understanding TypeScript Overview, VS Code, Commands`,
          voters: []
        },
        {
          id: 5,
          name: "Routing and Component Communication ",
          presenter: "Krishna/Ashok",
          duration: 2,
          level: "Intermediate",
          abstract: `Deepdive into Angular Application Routing and Component Communication`,
          voters: ['bradgreen', 'igorminar']
        }
      ]
    },
    {
      id: 2,
      name: 'Angular Training- St Paul',
      date: '4/15/2037',
      time: '9:00 am',
      price: 950.00,
      imageUrl: '/app/assets/images/ng-nl.png',
      location: {
        address: 'Travelers Inc',
        city: 'St Paul',
        country: 'USA'
      },
      sessions: [
        {
          id: 1,
          name: "Testing Angular 4 Workshop",
          presenter: "Pascal Precht & Christoph Bergdorf",
          duration: 4,
          level: "Beginner",
          abstract: `In this 6 hour workshop you will learn not only how to test Angular 4, 
          you will also learn how to make the most of your team's efforts. Other topics
          will be convincing your manager that testing is a good idea, and using the new
          protractor tool for end to end testing.`,
          voters: ['bradgreen', 'igorminar']
        },
        {
          id: 2,
          name: "Angular 4 and Firebase",
          presenter: "David East",
          duration: 3,
          level: "Intermediate",
          abstract: `In this workshop, David East will show you how to use Angular with the new
          ultra-real-time 5D Firebase back end, hosting platform, and wine recommendation engine.`,
          voters: ['bradgreen', 'igorminar', 'johnpapa']
        },
        {
          id: 3,
          name: "Reading the Angular 4 Source",
          presenter: "Patrick Stapleton",
          duration: 2,
          level: "Intermediate",
          abstract: `Angular 4's source code may be over 25 million lines of code, but it's really 
          a lot easier to read and understand then you may think. Patrick Stapleton will talk
          about his secretes for keeping up with the changes, and navigating around the code.`,
          voters: ['martinfowler']
        },
        {
          id: 4,
          name: "Hail to the Lukas",
          presenter: "Lukas Ruebbelke",
          duration: 1,
          level: "Beginner",
          abstract: `In this session, Lukas will present the 
          secret to being awesome, and how he became the President 
          of the United States through his amazing programming skills, 
          showing how you too can be success with just attitude.`,
          voters: ['bradgreen']
        },
      ]
    },
    {
      id: 3,
      name: 'NodeJS and Mongo DB',
      date: '5/4/2037',
      time: '9:00 am',
      price: 759.00,
      imageUrl: '/app/assets/images/ng-conf.png',
      location: {
        address: 'The Palatial America Hotel',
        city: 'Salt Lake City',
        country: 'USA'
      },
      sessions: [
        {
          id: 1,
          name: "How Elm Powers Angular 4",
          presenter: "Murphy Randle",
          duration: 2,
          level: "Intermediate",
          abstract: `We all know that Angular is written in Elm, but did you
          know how the source code is really written? In this exciting look
          into the internals of Angular 4, we'll see exactly how Elm powers
          the framework, and what you can do to take advantage of this knowledge.`,
          voters: ['bradgreen', 'martinfowler', 'igorminar']
        },
        {
          id: 2,
          name: "Angular and React together",
          presenter: "Jamison Dance",
          duration: 2,
          level: "Intermediate",
          abstract: `React v449.6 has just been released. Let's see how to use 
          this new version with Angular to create even more impressive applications.`,
          voters: ['bradgreen', 'martinfowler']
        },
        {
          id: 3,
          name: "Redux Woes",
          presenter: "Rob Wormald",
          duration: 1,
          level: "Intermediate",
          abstract: `Everyone is using Redux for everything from Angular to React to 
          Excel macros, but you're still having trouble grasping it? We'll take a look
          at how farmers use Redux when harvesting grain as a great introduction to 
          this game changing technology.`,
          voters: ['bradgreen', 'martinfowler', 'johnpapa']
        },
        {
          id: 4,
          name: "ng-wat again!!",
          presenter: "Shai Reznik",
          duration: 1,
          level: "Beginner",
          abstract: `Let's take a look at some of the stranger pieces of Angular 4,
          including neural net nets, Android in Androids, and using pipes with actual pipes.`,
          voters: ['bradgreen', 'martinfowler', 'igorminar', 'johnpapa']
        },
        {
          id: 5,
          name: "Dressed for Success",
          presenter: "Ward Bell",
          duration: 2,
          level: "Beginner",
          abstract: `Being a developer in 2037 is about more than just writing bug-free code. 
          You also have to look the part. In this amazing expose, Ward will talk you through
          how to pick out the right clothes to make your coworkers and boss not only
          respect you, but also want to be your buddy.`,
          voters: ['bradgreen', 'martinfowler']
        },
        {
          id: 6,
          name: "These aren't the directives you're looking for",
          presenter: "John Papa",
          duration: 2,
          level: "Intermediate",
          abstract: `Coinciding with the release of Star Wars Episode 18, this talk will show how
          to use directives in your Angular 4 development while drawing lessons from the new movie,
          featuring all your favorite characters like Han Solo's ghost and Darth Jar Jar.`,
          voters: ['bradgreen', 'martinfowler']
        },
      ]
    },
    {
      id: 4,
      name: 'UN Angular Summit',
      date: '6/10/2037',
      time: '8:00 am',
      price: 800.00,
      imageUrl: '/app/assets/images/basic-shield.png',
      location: {
        address: 'The UN Angular Center',
        city: 'New York',
        country: 'USA'
      },
      sessions: [
        {
          id: 1,
          name: "Diversity in Tech",
          presenter: "Sir Dave Smith",
          duration: 2,
          level: "Beginner",
          abstract: `Yes, we all work with cyborgs and androids and Martians, but 
          we probably don't realize that sometimes our internal biases can make it difficult for
          these well-designed coworkers to really feel at home coding alongside us. This talk will
          look at things we can do to recognize our biases and counteract them.`,
          voters: ['bradgreen', 'igorminar']
        },
        {
          id: 2,
          name: "World Peace and Angular",
          presenter: "US Secretary of State Zach Galifianakis",
          duration: 2,
          level: "Beginner",
          abstract: `Angular has been used in most of the major peace brokering that has
          happened in the last decade, but there is still much we can do to remove all
          war from the world, and Angular will be a key part of that effort.`,
          voters: ['bradgreen', 'igorminar', 'johnpapa']
        },
        {
          id: 3,
          name: "Using Angular with Androids",
          presenter: "Dan Wahlin",
          duration: 3,
          level: "Advanced",
          abstract: `Androids may do everything for us now, allowing us to spend all day playing 
          the latest Destiny DLC, but we can still improve the massages they give and the handmade
          brie they make using Angular 4. This session will show you how.`,
          voters: ['igorminar', 'johnpapa']
        },
      ]
    },
    {
      id: 5,
      name: 'Angular Training - Hawaii',
      date: '2/10/2037',
      time: '9:00 am',
      price: 400.00,
      imageUrl: '/app/assets/images/ng-vegas.png',
      location: {
        address: 'Waikiki Beach',
        city: 'Hawaii',
        country: 'USA'
      },
      sessions: [
        {
          id: 1,
          name: "Gambling with Angular",
          presenter: "John Papa",
          duration: 1,
          level: "Intermediate",
          abstract: `No, this talk isn't about slot machines. We all know that 
          Angular is used in most waiter-bots and coke vending machines, but
          did you know that was also used to write the core engine in the majority
          of voting machines? This talk will look at how all presidential elections
          are now determined by Angular code.`,
          voters: ['bradgreen', 'igorminar']
        },
        {
          id: 2,
          name: "Angular 4 in 60ish Minutes",
          presenter: "Dan Wahlin",
          duration: 2,
          level: "Beginner",
          abstract: `Get the skinny on Angular 4 for anyone new to this great new technology.
          Dan Wahlin will show you how you can get started with Angular in 60ish minutes, 
          guaranteed!`,
          voters: ['bradgreen', 'igorminar', 'johnpapa']
        }
      ]
    }
  ]

2.	So Our page is broken right now as we are using the event as single object and we changed it to array. So lets make the change in the component.html file of parent and use ngFor. 
3.	Update below code to events-list.component.html and Run Application.
<app-event-thumbnail *ngFor = "let event of events" #thumbnail [event] = "event"></app-event-thumbnail>

4.	* in front of ngFor Signifies that its an structural directive. Structural directives change the shape of DOM
 
 
5.	Lets do some styling on the element and use bootstrap and make changes to ngFor. Update code of events-list.component.html
<div>
  <h1>Upcoming Angular training events</h1>
  <hr/>
  <div class="row">
    <div *ngFor="let event of events" class="col-md-5">
      <app-event-thumbnail #thumbnail [event]="event"></app-event-thumbnail>
    </div>
  </div>
</div>

 

Handling Null Values with safe navigator operator: 
Make changes to one of the properties and make it as null and observe how the application behaves
Remove event from event-thumbnail.component.html and see how the application behaves . See the console to see the errors.
1.	Make changes to event-thumbnail.component.html as below. Observe in case of event being null we don’t have to put operator on location. Angular takes care of null check 
<h2>{{event?.name}}</h2>

<span>Location: {{event?.location.address}}</span>

2.	But in case of location missing for some data we need to add operator for location as well. Lets change our data and add online Url for One of the data . Make changes to Second object in events array. Like below:
id: 2,
      name: 'Angular Training- St Paul',
      date: '4/15/2037',
      time: '9:00 am',
      price: 950.00,
      imageUrl: '/app/assets/images/ng-nl.png',
      onlineUrl: 'www.learning.travelers.com',
3.	Now Observe that the application works fine but we see blank Online Url for other templates which we will fix in next exercise. 
 

Hiding and Showing Content with ngIf
In above exercise we saw Blank Online Url and Location Showing up across all events. To fic this we will use ngIf. *ngIf is also a structural directive that allows us to show content only when the expression is evaluated true.
1.	Update the Code For Location and Online Url as below. Observe that ngIF didn’t only hide the HTML but also commented out the rendering so that it improves performance.

<div class="well hoverwell thumbnail">
    <h2>{{event?.name}}</h2>
    <div>Date: {{event?.date}}</div>
    <div>Time: {{event?.time}}</div>
    <div>Price: ${{event?.price}}</div>
    <div *ngIf = "event?.location">
      <span>Location: {{event?.location?.address}}</span>
      <span>&nbsp;</span>
      <span>{{event.location?.city}},{{event?.location?.country}}</span>
    </div>
    <div *ngIf = "event?.onlineUrl" >Online Url: {{event?.onlineUrl}}</div>
  </div>

 

Hiding Component with the [Hidden] binding
If we are hiding and showing component frequently enough then its easy to hide components using binding. In Angular we can bind the HTML Property like hidden with Boolean values which will hide and show the component. Observe HTML Component. 
1.	Make Below code changes in child component.
<div [hidden] = "!event?.location">
      <span>Location: {{event?.location?.address}}</span>
      <span>&nbsp;</span>
      <span>{{event.location?.city}},{{event?.location?.country}}</span>
    </div>

 

Hiding and Showing Component using ngSwitch
1.	Certain time we want to show data where we can use ngSwitch to create the DOM Element based on the evaluating expression. Update below code in evets.thumbnail.component.html. Observe we are using ngSwitch on the Parent element and using ngSwitchCase which use the evaluated epression.
<div class="well hoverwell thumbnail">
    <h2>{{event?.name}}</h2>
    <div>Date: {{event?.date}}</div>
    <div [ngSwitch] = "event?.time">
        Time: {{event?.time}}
        <span *ngSwitchCase = "'9:00 am'">(Early Start)</span>
        <span *ngSwitchCase = "'12:00 pm'">(Late Start)</span>
        <span *ngSwitchDefault>(Normal Start)</span>      
      </div>
    <div>Price: ${{event?.price}}</div>
    <div *ngIf = "event?.location">
      <span>Location: {{event?.location?.address}}</span>
      <span>&nbsp;</span>
      <span>{{event.location?.city}},{{event?.location?.country}}</span>
    </div>
    <div *ngIf = "event?.onlineUrl" >Online Url: {{event?.onlineUrl}}</div>
  </div>

 

Styling Components with ngClass
Another feature provided by Angular where we can apply classes based on certain evaluation. Class Property can be bound directly to application or we can use ngClass instead as well
1.	Update below code in events-thumbnail.component.html. Observe we already  have a class well and ngClass is adding more classes to it.
<div  class= "well" [ngClass]="getStartTimeClasses()" [ngSwitch] = "event?.time">

2.	The value assignment can be evaluated or passed directly as expression to ngClass. Lets see how the expression is evaluated and how many ways we can pass in the data for classes to be applied to the component. Add below code in events-thumbnail.component.ts
getStartTimeClasses() {
    if (this.event && this.event.time === '8:00 am') {
      return 'green bold';
    } else {
      if (this.event && this.event.time === '12:00 pm') {
        return ['red', 'bold'];
      }
      return '';
    }
  }

Styling Components with ngStyle
Another feature provided by Angular where we can apply style based on certain evaluation. Style Property can be bound directly to application or we can use ngClass instead as well
1.	Update below code in events-thumbnail.component.html. We can have a Style already applied to the element and the ngStyle can be added in addition.
<div  [ngStyle]="getStartTimeStyle()" [ngSwitch] = "event?.time">

2.	Add getStartTimeStyle in events-thumbnail.component.ts. Observe we cannot send null and TS is giving error so we assign any as return type to the method.
getStartTimeStyle() : any {
    if (this.event && this.event.time === '8:00 am') {
      return {color: 'green', 'font-weight' : 'bold' };
    } else {
      if (this.event && this.event.time === '12:00 pm') {
        return {color: 'blue', 'font-weight' : 'bold' };
      }
      return '';
    }
  }

Observe the Application with above changes: 
 
