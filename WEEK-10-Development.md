# Index page
In Week 10, development work started for the application. As the app is planned to be a progressive web app, we looked for a UI library that would work well with mobile web apps. As such, we found Onsen UI, which is a frontend library that supports styling for mobile web applications. 

For the index page, there was no set purpose or content to the page just yet as the team was still hashing out the system flow of the app. The main purpose of making an index page at this point is just to get a feel of how the Onsen UI library works. 

So, Onsen UI has a ['Playground'](https://onsen.io/playground/) that shows users worked examples (a bit like Codepen) of how elements can be implemented. 

After looking through some examples and documentation, some main points that need to be followed when using Onsen-UI was noted: 
1. In order to get Onsen-UI working, the following css and js scripts must be linked in the head element: 
   `<link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsenui.css">`

   `<link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsen-css-components.min.css">`

   `<script src="https://unpkg.com/onsenui/js/onsenui.min.js"></script>`
2. After the `body` tag in a HTML document, all elements that should be rendered in the space of the page must be wrapped inside the `ons-page` tag as that is essentially the page wrapper that allows elements to be rendered inside the space of a page. 
3. Most of the onsen-ui elements use a `ons-` prefix to so most of the usual html tags will require this prefix to be in place in order to have the onsen ui styling. 

Just as something to jumpstart users in the process of using Onsen UI, they provide a [Kitchen Sink example](https://onsen.io/playground/?framework=vanilla&category=common%20patterns&module=kitchensink) page that contains many of the features that belong in the Onsen UI components library. 

Onsen-UI can be used with AngularJS, Vue and React but for our application, just the CSS+JS version should be adequate. 

The intention is that the front end will be developed using the Onsen UI styling properties but the back-end will use PHP to power the required functionalities. 

# Setting up database
