## Login/Logout

### Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

_**Acceptance Criteria**_

- [ ] There should be a form on the signup page to fill out 
- [ ] The form should have a textbox for email, username, password, confirm password.
- [ ] When the continue button is clicked the modal should close and should be redirected to splash page.

### Login

* As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

_**Acceptance Criteria**_

- [ ] The login page should show the login form.
- [ ] The form should have a textbox for email or username and password.
- [ ] When the login button is clicked the user should be logged in and redirected to the main feed page.

### Demo user

* As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up

_**Acceptance Criteria**_

- [ ] A demo user login button is clearly visible on both the /signup and /sign-in pages.

## Posts

* As a logged in user I would like to create/view/edit/delete my posts and the relevant information associated with each post

### View Posts

_**Acceptance Criteria**_

- [ ] As a logged in user I want to be able to see a post that contains the post’s image, caption, likes, and comments.

### Comments

_**Acceptance Criteria**_

- [ ] As a logged in user I want to be able to see a post that contains the post’s image, caption, likes, and comments.
- [ ] In the post container I will be able to click a button to add a comment to a post.
- [ ] I will see my comment populate on the very top of the post’s comment section.
- [ ] I will be able to edit and/or delete my comment after posting.

### Likes

_**Acceptance Criteria**_

- [ ] As a logged in user I want to be able to like and unlike posts.
- [ ] I will be able to add a like to a post by clicking the like button.
- [ ] If I have already liked a post, I can click the same like button to unlike that post.
- [ ] I will be able to edit and/or delete my comment after posting.

### Edit Post

_**Acceptance Criteria**_

- [ ] As a logged in user I want to be able to make changes to posts that I own, including changing the caption.
- [ ] In the post container I will be able to change the post’s caption in a dropdown form

### Delete Post

_**Acceptance Criteria**_

- [ ] As a logged in user I want to be able to delete a post that I have created.
- [ ] In the post container I will be able to click a button to delete a post.



* **Delete Post**: As a logged in user I want to be able to delete a post that I have previously created.
  * In the Post View menu dropdown:
    * I will be able to click a button to delete a post
    * I will receive a confirmation message before actually deleting the post
      * So I have the option to remove a post that I no longer want to be on the site

## Feed
* **View Feed**: As a logged in user I want to be able to view the images/posts from users that I follow. I would like the ability to continuously scroll through these posts.
  * While on the Feed page:
    * I will be able to see various posts (housed in their respective Post Viewers)
    * I will be able to see the posts’ comments and like-count
      * So I can view other user’s content along with the content’s metadata.
    * I will be able to continuously scroll down the page and have the posts automatically load as I scroll
      * So I can seamlessly view content without having to stop and click any buttons.
* **Create Post/Upload Image**: As a logged in user I want to be able to interact with an upload form to make a new post that contains an uploaded image and a caption. 
  * From the upload form on the Feed (or Profile) page:
    * I can upload an image directly from my computer
    * I can add a caption to this image
      * So I can share my content with other users
      * So I can add descriptive details about my content
    * After posting, while on the Feed or Profile page:
        * I will be able to see my new post populate onto the page

## User Profile 
* **Profile Page**: As a logged in user, I would like an easy to find button in the navigation bar that would allow me to visit my personal page.
  * From any page:
    * I can click on a Profile button in the navigation to access my profile page
      * So that I can view my posts and followers
* **Other User Profile Page**: As a logged in user, I would be able to click on a user’s name to be able to access their profile page:
  * While on the Feed page: 
    * I can click on the user’s name to visit their page
      * So that I can view more of their posts, see their followers, and follow them

