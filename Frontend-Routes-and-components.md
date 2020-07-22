Our components will be organized as something like the following:

* Root
  * App
    * NavigationBar
    * (Main Content)
    * Footer

The following routes, which were defined in App, will be rendered in the Main Content.

* /
  * Splash
* /login 
  * SessionForm
* /feed
  * ArticleIndex
    * ArticleIndexItem
* /signUp
  * SessionForm
* /signOut
  * SessionForm
* /users/:username
  * UserProfileComponent
  * ArticleIndex
    * ArticleIndexItem
* /ArticlesUpload
  * ArticleUploadForm
* /articles/:article_id
  * ArticleShow
