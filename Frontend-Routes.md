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
                * SessionContainer
*     /signup
         * SessionForm
                * SessionContainer
*     /videos
         * VideoIndexItems
*     /videos/:videoId
         * VideoShowContainer
            	* VideoIndexItem
		* UpNextContainer
			*VideoIndexItems
		* CommentsContainer
			*CommentsEditContainer
			*CommentsCreate
			*CommentsForm
		* LikesContainer
*     /users/:userId
        * ProfileComponent
                * VideoIndexItems
                * SubscribeIndexItem

All pages will have the NavBar which includes the SearchBar, and the SideBar.
        

