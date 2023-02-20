This project is a single page application. A single page application (SPA) is a web application that loads a single HTML page and dynamically updates its content as the user interacts with the application. Instead of loading new pages every time the user clicks a link or performs an action, the SPA updates the content on the same page.

Routing is an essential part of building a SPA because it enables users to navigate between different views or components within the application. Routing allows you to define different URLs for different views, so users can access those views directly via their browser's address bar or by clicking links within the application.

Without routing, it would be challenging to create a seamless user experience for your SPA. Users would have to manually refresh the page or navigate through complex menu systems to access different views within the application. This can be frustrating and may lead to a high bounce rate or user abandonment.

## 🗺️Hash based routing
In hash-based routing, the application uses the URL fragment identifier (the part of the URL after the '#' symbol) to represent different views or components within the application. For example, the URL `https://example.com/#/home` might represent the home view, while `https://example.com/#/about` represents the about view.

Pros | Cons 
--- | ---
Simple to implement and works well in older browsers that do not support the HTML5 History API | URLs can look cluttered and less user-friendly
It is easy to encode and decode state parameters in the URL hash | The hash part of the URL is not sent to the server, which means that search engines may not be able to crawl the content of the application
The application can quickly respond to URL changes without having to reload the entire page | 

## 🗺️Path based routing