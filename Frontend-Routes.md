# User-facing routes

## `/`
If the user is not logged in, this page displayed the top three stories, as well as a navigation bar with login/signup. If the user is logged in, this page displays the user's personal feed, as well as a navigation bar that can navigate to their profile page, can navigate to the new story page, or give them the ability to log out.
* `GET /`

## `/login`
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/stories/new`
This page displays a form with which a logged in user can write a new story, as well as the navigation bar.
* `GET /stories/new`
* `POST /stories/new`

## `/stories/:id`
This page displays the story that is associated with said id, as well as the title associated with it. At the bottom of the page, all the comments that are associated with said story are displayed. A comment form is displayed just below the story and above the comments. If the user is logged in, the user can type and post comments. If the user is logged out, they are redirected to the login page. The navigation bar is displayed at the top of the page.
* `GET /stories/:id`

## `/profile/:id`
This page displays the user's username at the top, as well as their avatar (if they have one). An optional bio is provided below that, as well as the stories they have written. The user's likes and who they follow are displayed in separate tabs. The navigation bar is at the top of the page.
* `GET /profile/:id`