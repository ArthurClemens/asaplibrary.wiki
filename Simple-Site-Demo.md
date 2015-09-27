This demo shows how UI events from navigation elements are the triggers to load the other application movies.

## Background

The application is set up with 4 different movies:
1. `SimpleSite` - the application that does not contain assets itself, but it loads the other app parts (SWF movies)
1. `menu` - the top navigation with 2 buttons
1. `home` - the home screen with 2 buttons
1. `gallery` - this app's destination

The base class of each movie is a [LocalController](http://arthurclemens.github.io/asaplibrary/html/org_asaplibrary_management_movie_LocalController.html) (API) that notifies the central [MovieManager](http://arthurclemens.github.io/asaplibrary/html/org_asaplibrary_management_movie_MovieManager.html) (API) that it is loaded and ready to play.

This happens with the first movies that are loaded: `home.swf` and the main navigation, `menu.swf`.

Each movie / local controller is responsible for its own event handling. For example, `HomeController` will receive a button click event and then dispatches a new `NavigationEvent`:

~~~actionscript
public class HomeController extends ProjectController {
    public var tRoundedBtn : SimpleButton;
    public var tPictureBtn : SimpleButton;

    function HomeController() {
        super();
        addEventListener(MouseEvent.CLICK, handleButtonClick);
    }

    // Called when a thumb is clicked.
    private function handleButtonClick(e : MouseEvent) : void {
        switch (e.target) {
            case tRoundedBtn:
            case tPictureBtn:
            default:
                dispatchEvent(new NavigationEvent(AppSettings.GALLERY_NAME, this));
        }
    }
}
~~~

The `NavigationEvent` is a simple data container.

And because `AppController` is listening for `NavigationEvents`:

~~~actionscript
addEventListener(NavigationEvent._EVENT, handleNavigationUpdate);
~~~

`AppController` handles the update, and updates the `NavigationManager` that functions as glue between `AppController` and the menu:

~~~actionscript
protected function handleNavigationUpdate(e : NavigationEvent) : void {
    var state : String = e.state;
    var navMan : NavigationManager = NavigationManager.getInstance();
    if (state == navMan.getState()) return;
    // else: a new state
    navMan.setState(state);

    var lc : ILocalController = MovieManager.getInstance().getLocalControllerByName(state, true);
    if (lc != null) {
        // already loaded
        showMovie(lc);
    } else {
        loadNewMovie(state);
    }
}
~~~

[Online Demo](http://arthurclemens.github.io/asaplibrary/examples/SimpleSite/web/SimpleSite.html)
