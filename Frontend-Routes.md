Our components are organized as follows:

    Root
        App
            SideBar
            NavBar
                  SearchBar
            (main component goes here)
            Footer

The following routes, defined in App, will render components between SideBar, NavBar and Footer.

*     /
        * Splash
*     /login
        * SessionForm
*     /signup
        * SessionForm
*     /videos
        * VideoIndex
            * VideoIndexItem
*     /users/:userId
        * ProfileComponent
        * VideoIndex
            * VideoIndexItem
        * CommentIndex
            * CommentIndexItem
        * LikeIndex
            * LikeIndexItem
        * SubscribeIndex
            * SubscribeIndexItem
*     /videos/new
        * VideoUploadForm
*     /videos/:videoId
        * VideoShow
*     /videos/:videoId/edit
        * VideoEditForm
