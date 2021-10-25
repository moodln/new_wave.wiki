## Organization for Frontend Components: 
---
* Root 
  * App
    * `NavSidebar`
        * `NavLinks`
        * `CurrentUserBlurb`
    * [Main Component]
    * `RightBar`
---
The following routes will be defined in the `App` Component, and will render the components as the [Main Component] above. The `NavSideBar` and `RightBar` components are not rendered for the `/` or `/login` routes. 

## If not logged in:
---
*`/`
    * `SplashContent`
        * `LoginHeader`
        * `JoinPrompt`
*`/login`
    * `LoginForm`
---

Note: We cannot have a shared session form for signup/sign in as they are quite different from each other for Quacker.

## Either: 
---
*`/explore`
    *`SearchBar`
    *`PostsIndex`
        *`PostsIndexItem`
*`/users/:userId`
    *`ProfileBanner`
    *`UserInfo`
    *`ProfileTabs`
        *`PostsIndex`
            *`PostsIndexItem`
*`/posts/:postId`
    *`PostDetails`
    *`RepliesIndex`
        *`ReplyIndexItem`
*`/replies/:replyId`
    *`ParentPostDetails`
    *`ReplyDetails`  