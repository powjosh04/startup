
# Student Sustenance (Campus Food and Event App)

[My Notes](notes.md)

As a college student it is always great to be able to find free food and events around campus. It not only helps keep us physically fed, but also socially fed as we go with our friends and meet new people. For my startup I would like to make an application where students can share the location of free food and events they find around campus. Once completed, students will be able to upload a picture and location of any event around campus. Then other students will be able to see the location of the event on a campus wide feed and be able to remove it once it is over. This will help students stay fed and help build community and knowledge of events all around campus. 

The sections below will describe what my application is, what it is supposed to do, and the technologies that it will use.

### Elevator pitch

When going to school the last thing students want to worry about is the cost of food. Now imagine if there was an app that was always updated with free food and event information all around campus. The Student Sustenance app will be able to help students conveniently track the location of free meals and events around campus in real time. Helping students to not only stay physically full but also socially as they attend events with their friends and meet new people! 

### Design

![Draft image 1.](IMG_0125.jpeg)
![Draft image 2.](IMG_0128.jpeg)
![Draft image 3.](IMG_0129.jpeg)

The sequence diagram below shows the applications backend as the users interact with it.

```mermaid
sequenceDiagram
    actor User
    User ->> Login: Enter login information
    Login ->>Feed: See events
    Feed ->>About: See information
    Feed->>Feed: user uploads event
    Feed->>Feed: user removes event
    Feed->>Feed: updates events
    Feed -->>Login: Login
    About->>About: API to generate image
    About -->>Login: Login
```

### Key features

- Secure log in, log out, and registration
- View campus events in real time
- Upload the location and a picture of current campus events
- Remove when it has ended

### Technologies

I am going to use the required technologies in the following ways.

- **HTML** - Correct HTML structure. Three different views. A log in view, feed view, and about view.
- **CSS** - Good styling. Application will fit on a variety of different sizes of screens.
- **React** - App registration. Upload, post, and delete events. Switch views.
- **Service** - A database that stores user and event information. Call to a third party API to generate random image of food on about page through https://foodish-api.com/api/
- **DB/Login** - Stores login information and events.
- **WebSocket** - Live relay of event information from one device to another.
  
## 🚀 Specification Deliverable

> [!NOTE]
> Fill in this sections as the submission artifact for this deliverable. You can refer to this [example](https://github.com/webprogramming260/startup-example/blob/main/README.md) for inspiration.

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Git commit requirement). - I have done 35 commits over the last 3 days.
- [x] Proper use of Markdown. - I studied markdown formatting and did my best to use it properly.
- [x] A concise and compelling elevator pitch. - I created an elevator pitch stating what my application is and some of its purposes. 
- [x] Description of key features. - I described key features of the application I want to make.
- [x] Description of how you will use each technology including your 3rd party API and use of WebSocket. - I described my use of all the technologies including websocket to update the feed of my application and a 3rd party API to generate images.
- [x] One or more rough sketches of your application. Images must be embedded in this file using Markdown image references. - I included 3 images that I drew by hand as rough sketches of my application.

## 🚀 AWS deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] **Rented EC2 server** - I did this part on 9/13.
- [x] **Leased domain name** - I completed this on 9/14.
- [x] **Server accessible** from my domain: [[https://powellcs260startup.click](https://powellcs260startup.click/)] - I completed this part on 9/14.

## 🚀 HTML deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits) - I have committed more than 10 times for this deliverable
- [x] **HTML pages** - There 3 login, feed, and about pages.
- [x] **Proper HTML element usage** - I used proper html on all 3 pages.
- [x] **Links** - The links between pages work and to my github.
- [x] **Text** - There is textual content on about page.
- [x] **3rd party API placeholder** - There is a food api placeholder on the about page.
- [x] **Images** - There are placeholder images on the food feed pages.
- [x] **Login placeholder** - Login placeholder on the first page.
- [x] **DB data placeholder** - There is a current food page that will pull from a database with the option to remove under each post and add at the bottom of the page.
- [x] **WebSocket placeholder** - A section of the current event page will update in real time as users add and remove events

## 🚀 CSS deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits) - I have committed more than 10 times for this deliverable.
- [x] **Visually appealing colors and layout. No overflowing elements.** - No elements are overflowing. I think the colors look great.
- [x] **Use of a CSS framework** - I used tailwind for my framework. (Swapped to bootstrap on 10/8 due to issues getting it to work)
- [x] **All visual elements styled using CSS** - I styled everything using css
- [x] **Responsive to window resizing using flexbox and/or grid display** - It is responsive to resizing and looks good on a variety of screen sizes.
- [x] **Use of a imported font** - I used Inter for my startup.
- [x] **Use of different types of selectors including element, class, ID, and pseudo selectors** - Added selectors to reinforce framework as well as add a zoom affect as buttons are hovered over.

## 🚀 React part 1: Routing deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits) - Simon deployed 10/7, as of 10/8 I have 10+ commits for this assignment.
- [x] **Bundled using Vite** - I have correctly bundled it using vite
- [x] **Components** - There are multiple react components (App.jsx, Login.jsx, Feed.jsx, and About.jsx)
- [x] **Router** - I imported the the router elements and used a routing structure to switch between views.

## 🚀 React part 2: Reactivity deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)-Simon deployed 10/21, 10+ git commits for this assignment
- [x] **All functionality implemented or mocked out** - All technologies that will be added are mocked out and ready to be fully implemented in future deliverables.
- [x] **Hooks** - Usestate manages login/logout, feed posts, event form, and for my API placeholder. Useeffect manages websocket notifications.

## 🚀 Service deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)-Simon deployed 11/5, 10+ git commits for this assignment as of 11/6
- [x] **Node.js/Express HTTP service** - Created a backend for service using express and Node.js
- [x] **Static middleware for frontend** - Created express static middleware for frontend application files
- [x] **Calls to third party endpoints** - Calls to TheMealDB.com for a random food image.
- [x] **Backend service endpoints** - Add authentication endpoint and feed event endpoints.
- [x] **Frontend calls service endpoints** - Front end calls back end for authentication and for event creation, deletion, and retrieval. 
- [x] **Supports registration, login, logout, and restricted endpoint** - All of these functions are supported and protected by middleware.
- [x] **Uses BCrypt to hash passwords** - Bcrypt is used for password encryption for storage and login.

## 🚀 DB deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)-Simon deployed 11/16, 10+ commits for the assignment 11/16
- [x] **Stores data in MongoDB** - Data is stored in MongoDB and images are stored in an S3 bucket
- [x] **Stores credentials in MongoDB** - Credentials are stored in MongoDB

## 🚀 WebSocket deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)-Simon deployed 12/7, 10 git commits 12/7
- [x] **Backend listens for WebSocket connection** - Backend listens for websocket connection.
- [x] **Frontend makes WebSocket connection** - Frontend posts to websocket connection
- [x] **Data sent over WebSocket connection** - data is sent and received over websocket.
- [x] **WebSocket data displayed** - Notifications are displayed through websocket
- [x] **Application is fully functional** - All intended features are implemented!

Change from my development environment!

Change from github/vs code web console!
