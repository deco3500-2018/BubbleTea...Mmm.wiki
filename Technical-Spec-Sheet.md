# Front-End
Using the Onsen-UI library as the styling framework for the front-end of the application. 

## Instructions
So, Onsen UI has a ['Playground'](https://onsen.io/playground/) that shows users worked examples (a bit like Codepen) of how elements can be implemented. 

After looking through some examples and documentation, some main points that need to be followed when using Onsen-UI was noted: 
1. In order to get Onsen-UI working, the following css and js scripts must be linked in the head element: 
   `<link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsenui.css">`

   `<link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsen-css-components.min.css">`

   `<script src="https://unpkg.com/onsenui/js/onsenui.min.js"></script>`
2. After the `body` tag in a HTML document, all elements that should be rendered in the space of the page must be wrapped inside the `ons-page` tag as that is essentially the page wrapper that allows elements to be rendered inside the space of a page. 
3. Most of the onsen-ui elements use a `ons-` prefix to so most of the usual html tags will require this prefix to be in place in order to have the onsen ui styling. 
4. Onsen-UI uses `modifiers` to attach different attributes to specific elements. For example, a text input field will automatically render using either Apple design or Material design depending on which platform the app is being accessed. However, the text input field can be tagged with a `modifier` so that it displays a specific style of text input field regardless of platform. For example, attaching `modifier="underbar"` means that the text input field's automatic platform-based rendering has been overridden and will now render in the 'underbar' format only.

# Back-End
Using PHP as the primary backend language to connect the front end to the database. Used to echo data from the database to dynamically generate content and pages. 

# Database
Using _phpmyadmin_ to manage the database. The database is written in SQL. 