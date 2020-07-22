Our components will be organized as something like the following:

* Root
  * App
    * NavigationBar
    * (the main component will go here)
    * Footer

The following routes, which were defined in App, will render components between the NavigationBar and the Footer.

* /
  * Splash
* /login 
  * SessionForm
* /signUp
  * SessionForm
* /feed
  * ArticleIndex
    * ArticleIndexItem
* /users/user_id
  * UserProfileComponent
  * ArticleIndex
    * ArticleIndexItem
* /articles/new
  * ArticleForm
* /articles/:article_id
  * ArticleShow
* /articles/:article_id/edit
  * ArticleForm