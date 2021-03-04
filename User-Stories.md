# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      *So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Stories.
      * So that I can easily log out to keep my information secure.

# Stories
## Write Stories
* As a logged in user, I want to be able to write stories for others to see on the website.
  * When I'm on the /story/new page:
    * I can write and submit a new story
* As a logged out user, I want to be able to be redirected to the sign in/register page
  * When I'm on the /story/new page:
    * I can be redirected to log in
      * So I can either sign in or create an account

## Edit stories
* As a logged in user, I want to be able to edit my own stories (and no others)
  * When I'm on the /story/:id/edit page:
    * I can edit and submit a story

## Delete stories
* As a logged in user, I want to be able to delete my own stories (and no others)
  * When I'm on the /story/:id/delete page:
    * I can delete a story
      * and be redirected to my home page

## Viewing stories
* As a logged in user, I want to be able to view an unlimited amount of stories
  * When I'm on the / page:
    * I can view an unlimited amount of stories

* As a logged out in user, I want to be able to view a limited amount of stories
  * When I'm on the / page:
    * I can view aa limited amount of stories


# Comments

## Viewing comments
* As both a logged in and logged out user, I want to be able to view all the comments associated with the story
  * When I'm on the /stories/:id page:
    * I can view an unlimited amount of comments

## Creating comments
* As a logged in user, I want to be able to create comments associated with different stories
  * When I'm on the /stories/:id/comments
    * I want to be able to post a new comment
      * So others can read my thoughts on the story

## Edit Comments
* As a logged in user, I want to be able to edit my own comments (and no others)
  * When I'm on the /stories/:id/comments/:id/edit page: ((Potentially simpler)) ((/comments/:id/edit))
    * I can edit my comments

## Delete Comments
* As a logged in user, I want to be able to delete my own comments (and no others)
  * When I'm on the /stories/:id/comments/:id/delete page: ((Potentially simpler)) ((/comments/:id/delete))
    * I can delete my comments

# Follows/Feed
## Following a user
* As a logged in user, I want to be able to follow other users
  * When I'm on the /profile/:id page:
    * I can follow other users

## Unfollowing a user
* As a logged in user, I want to be able to unfollow other users
  * When I'm on the /profile/:id page:
    * I can unfollow other users

## Viewing feed
* As a logged out user, I want to be able to view a limited feed
  * When I'm on the / page:
    * I can view up to 3 stories
*As a logged in user, I want to be able to view my personally curated feed
  * When I'm on the / page:
    * I can view all of the stories of users I follow

# Likes

## Liking a story
* As a logged in user, I want to be able to like different stories
  * When I'm on the /story/:id page:
    * I can like a story
      * To show that I appreciate it

## Un-liking a story
* As a logged in user, I want to be able to un-like different stories
  * When I'm on the /story/:id page:
    * I can un-like a story
      * To show that I made a mistake