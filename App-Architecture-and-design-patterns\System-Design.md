Some anno about John Sundell's talk "The lost art of System Design"

App architecture

Sundell’s The Lost Art of System Design


Design Patterns, as MVC, MVVM and VIPER are not equivalent to architecture, so just following them doesn’t mean that a project will have a good architecture

For example, if N different engineers were to develop an app using MVC we would have N different architectures. Because besides MVC definitions of it’s layers and how they interacts, what should we do with URLSession? Is it part of an additional Networking Layer?

Apple has it’s problems to set this other layers too, and the best proof of it is how many singletons they use

 So app design pattern is awesome as a starting point, but is not a complete solution for architecture. Here enters System Design.
Design Pattern + System Design = Architecture


 Decomposition (breaking things up)

“Separating each task  they can be performed, maintained and tested in isolation” 

-> ChildViewControllers, services, view models and logic controllers are great tools to split up big view controllers.

Good practice: Visualize all the parts of a new feature before starting to code can really save us time and help us spot problems early on.

It’s really bad to deal with everything in one big file
So it’s really good to break into a lot of small pieces - easier to test and maintain
Obviously this gets hard when we have to work with UI development
 
Example: A podcast app - it’s UI have a header, a list and actions at the bottom
The most common way would be to create a single PodcastViewController
With all it’s UI components and 
handling data loading, model decoding, image loading, caching, data extraction, handling cell taps and button taps

How to improve code design
1. Break into child controller -> HeaderViewController, ListViewController, ActionsViewController
Looking to this 3 child controllers responsibilities:
HeaderVC = Data loading, model decoding, caching, data extraction, image loading
ListVC =  Data loading, model decoding, caching, data extraction, handling cell taps
ActionsVC = Data loading, model decoding, caching, data extraction, button taps  

	We see that they have a lot of common functionality = [Data loading, model decoding, caching, data extraction] - and just separating without designing would make a lot of duplicated code

	So we spread this responsibilities into services:
		SYSTEM-WIDE - can be used across the app, different parts and screens)
			Data Loading -> Networking Service
			Data Caching -> Cache Service
		
		DOMAIN SPECIFIC - Specifically relate to loading and present podcasts
		Model decoding -> [PodcastLoader]
		Data extraction -> [PodcastViewModel / Presenter / ..] 
		
	So the initial PodcastViewController with massive size and a lot of responsibilities was splitter up in:
	
	Caching Service —— PodcastLoader —— Networking Service
 			PodcastLoader —— PodcastViewModel
	        HeaderVC; ListVC, ActionsVC —— PodcastViewModel

	This is a really goof architecture approach In the view level, but it can be also done In app level putting all this code into a PodcastKit for example, creating. Domain specific framework. This can be done for others app domains, as features or Analytics for example, modeling them as frameworks. Now we have also decomposition in app level.  

Locks and Keys
When handling optionals that could not really be optionals, as a user object, we usually use guard statements. What is really awkward, cause it doesn’t makes sense for the app to do not have an user, and this failure condition will end up never happening.
That’s where enters `LOCK` and `KEY`. In this case our lock is "Requires a User” and our key “User model”.
We can split our code base into `no user exists` and `a user always exists`. So when ew build features like UserManager, FriendsList, Profile, Inbox we can guarantee that a user exists.

An object shouldn’t be created until all of its required dependencies are available.
By using a required model or model as key to open a lock, we’ll end up with a much more predictable system design.

Factories can be a great abstraction to use in order to make it easy to get an overview of where objects are created.


How to do it?

A good option is to use the Factory Pattern = A object that creates other objects
	Root Factory - doesn’t require any locks:
		makeImageLoader() -> ImageLoader
		makeLoginController() -> LoginController
		
		can even create another Factories:
		makeUserBoundFactory(for user: User) -> UserBoundFactory
			This enables us to have a factory bounded to the loged in user, so now on we will crate objects realted to this loged user, without having to always guard let ir again
			
		
		In this flow the factory creates the loginViewController and injects itself in the controller and the loginController can safely retain the factory once factories do not retain the objects that they create.
		Meaning that when the LoginController has the user model (logged in user) it can use as the key to create the userBoundFactory and so it can use that factory to create new objects that are dependent on the user. For example a makeHomeViewController method, all having a non optional user model.
		And this design itself can continually be used along. The UserBoundFactory can inject itself in the HomeViewController that can use this factory to create user dependent objects, as `makeDetailViewController` and `makeSenderPresenter`, always with the user model guaranteed.
		 
Best practices -> Use dependency injection instead of singletons

3. Abstraction
To avoid familiar code, as repeated table views, networking and so on

Are great tools to create boundaries between many parts of a system, each with its own scope and area of responsibility
Using Generics and Protocols easily let you define custom abstractions to reduce duplication and be more flexible
Its perfectly fine to be inspired by other techniques, platforms and design patterns -as long as we stay consistent. (Aka we can use Presenters without using MVP, or use ViewModels without using MVVM itself)

Generics
Its really common to have to rewrite UITableVIewDelegate and DataSource. For many different controllers as: MessageListVIewController, FriendsListViewController, CommentsViewController and so on.

How to improve?
Generics to the rescue

We can create a final class, not to be inherited, but to reuse list view controllers init with models and handlers that will be used to compose table view delegate and data source.

Example:
```Swift
final class ListViewController<ModelLoader: ListModelLoader, ActionHandler: ListActionHandler>: UIViewController where ModelLoader.model = ActionHandler.model {
	private let modelLoader: ModelLoader
	private let actionHandler: ActionHandler

	init(modelLoader: ModelLoader, actionHanlder: ActionHandler) {
		self.modelLoader = modelLoader
		self.actionHandler = actionHandler
		super.init(nibName: nil, bundle: nil)
	}

	// handle UITableView delegate and data source 
}
```
As a final it cannot be inherited, what makes sense cause this is a generic specific approach.


So, following what was said above, instead of rewriting all again for MessageListVIewController, FriendsListViewController, CommentsViewController and so on, we would use like this:
	MessageListViewController -> ListViewController(modelLoader: MessagesLoader(), actionHandler: MessageActionHandler()))
	FriendsListViewController  -> ListViewController(modelLoader: FriendsLoader(), actionHandler: FriendsActionHandler()))
	…

This way we separate more domain code from generic one, in this case Table view delegate and dataSource for list view controllers

	2. Protocols
UserManager —— Database
And as time pass we end up using the same concrete solution for other types, as: NoteManager, MessagesManager..what lets Database as a complex and non-feature proof code

Instead we can us a DatabaseProtocol what free us to use CoreData following this protocol, or a mockDatabase for tests, or even, change in the future for Realm just following this protocol (what makes it simpler to maintain as we don’t need to change the Managers that uses DatabaseProtocol.



We should always bring new concepts, patterns, and techniques to keep improving our code.

Main idea here is to keep a more freely way. Not a fixed design pattern.

We should have in mind that the best app architecture that:
Was decomposed to separate, focused components for easier use and maintainability
 Uses locks and keys to restrict global access and remove non-optional optionals, making things more predictable
Uses abstractions to couple all of its subsystems to avoid repetitive code, in a consistent manner.
We’ve create to fit out projects, by combining standard patterns and techniques with system design.