# Bookmark Routes
- This page displays a user's bookmarks. A user can save or delete a bookmark.
    - **`POST`** - `'/bookmarks'`
    - **`DELETE`** - `'/bookmarks'`
# User Routes
- This page allows a user to follow or unfollow a user. A user can also delete one of their stories.
    - **`POST`** - `'users/:id/follow'`
    - **`DELETE`** - `'users/:id/follow'`
    - **`DELETE`** - `'users/my-stories/:id/delete'`
# Stories Routes
- This page allows a user to comment, delete, or edit.
    - **`GET`** - `'stories/:id/comments'`
    - **`POST`** - `'stories/:id/comments'`
    - **`DELETE`** - `'stories/:id/comments'`
    - **`PATCH`** - `'stories/:id/comments'`
# Stories Likes Routes
- This page allows a user to like or unlike a story.
    - **`POST`** - `'stories/:id/likes'`
    - **`DELETE`** -`'stories/:id/likes'`