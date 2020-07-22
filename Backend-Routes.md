# Backend Routes
--------
# HTML
* GET / StaticPagesController#root
--------
# API Endpoints
# Users
* POST /api/users signs up a user
* GET /api/users/:user_id returns a users articles
--------
# Session
* POST /api/session - Logs in a user
* DELETE /api/session - Logout a user
-------- 
# Articles
* GET /api/articles/ - return all the articles
* GET /api/articles/:article_id - returns a specific article
* POST /api/articles/ - will create a new article
* PATCH /api/articles/:article_id - edits an article description
* DELETE /api/articles/:article_id - deletes an article
--------
# Responses 
* POST /api/articles/:article_id/responses - adds a response to an article
* DELETE /api/responses/:response_id - will remove a response
--------
# Follow
* POST /api/users/:user_id/follow - will start following a user
* DELETE /api/users/:user_id/follow - will stop following a user