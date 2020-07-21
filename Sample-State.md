```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "CenterPerson1",
        uploadedArticles: [23, 651],
        likedArticles: [6,71],
        followedUsers: [5, 42]
      },
      2: {
        id: 2,
        username: "CenterPerson2",
        uploadedArticles: [8, 124],
        likedArticles: [55, 99, 712],
        followedUsers: [9]
      }
    articles: {
      12: {
        id: 12,
        article_url: "https://www.center.com/article/12",
        description: "My first blog post to Center.com",
        uploader_id: 7,
        comments: [2, 7, 17],
        viewCount: 45,      
      },
      76: {
        id: 76,
        article_url: "https://www.center.com/article/76",
        description: "A new Study about dogs",
        uploader_id: 5,
        comments: [9, 15, 28, 78, 110],
        viewCount: 115,      
      },
    },
    responses: {
      17: {
        id: 17,
        body: "wow so cool",
        author_id: 3,
        video_id: 3,  
      },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect account or password"],
    loggedOut: ["Please log into Center"]
  },
  session: { currentUserId: 6 }
}
```