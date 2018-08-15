Apple describes that MVC is made of these 3 sub-patterns:  
<br>
`Composite pattern` – The composite pattern describes a group of objects that is treated the same way as a single instance of the same type of object. In this case views and the view hierarchy.  
`Strategy pattern` – The controller defines the views strategy. Views are responsible for their own visual aspects but delegate all decisions to the controller.  
`Observer pattern` – All model changes should be observed for those who have interest.
<br>

### Notes
- In MVC the base controller usually have the main stored model.
- Controllers have to observe models and can do it through Notifications, using NotificationCenter for example.
- The app construction is based around UIApplication, AppDelegate, main window and it's root view controller.
- Controller layer is in charge of all construction.
- Views layer are kept apart from model and don't know about application details.
- Controller transforms model properties into child views.

#### Model changes:
- Deleting a row:  
1. Table view sends action; 
2. View Controller changes model; 
3. View Controller observes model changes; 
4. View Controller changes view.

This is the complete event loop in MVC. The UI was updated observing the model change and not directly the view action, so the UI updates as expected even if the origin of the model changes would be other as a network event, or if the model rejects the change. This approach guarantee that the view layer is in sync with the model layer

#### Changing The View-State
In MVC models has only it's on states that could be considering in a saving operation, all other states as sorting and navigation are excluded from them. This other states, or view-states as we commonly call it, doesn't have a specific layer. Any view or view controller, if possible, can automatically update it's own view-state in response to user events, without propagating the changes. For example, a UIButton may change isSelected from false to true in response to a user touch event. This is the `View - changes it's own states` loop inside the MVC flow.  
This event loop can be longer when the view cannot update it's own view state by itself, for example when a UIButton titleLabel should change after selection. In this case we are referring to `View -> sends action to Controller`, which `changes it's internal state` and then 'changes view in response to interna state change'. Besides having another step, now there's the chance for more customized updates in the view or state changes across other views in the hierarchy.

#### Tests
3 types - ui, unit and integration tests.  
- `UI` -As we know ui tests are error prone and even worst when running in a CI/CD environment. However it's good to use this technique to verify interface inputs, flows, and test the interface outputs.  
- `Unit` - It's good to test isolated functions and their behavior.
- `Integration` - Great to test within app context, creating parts of the app and testing the propagation between objects
<br>
In MVC besides Model, that is totally apart from the other app layers, _integration_ tests are the best option to implement code level testing.

Integration tests should mock model and root navigation. Testing layout through the controller table view protocols and also segues/transitions to validate navigation and data between controllers are other great thing to test too. For more details please refer to [iOS\Tests section](https://github.com/marinofelipe/personal_todo_management/wiki/iOS-things%5CTests)

#### Consideration

The advantages are that Cocoa is made using MVC pattern, it generally has the least code and it's the most simple of all designs, so it's easy to understand it's tricks.  
<br>
But here come it's problems:  
1. Observer Pattern failure - 
Cocoa does not provide ways to verify if the observer pattern is being correctly followed, so it's really easy to do not read and subscribe a model. Some examples are when the model is used in construction but not subscribed to following change notifications or when updating the view hierarchy without receiving the observation call from the model in cases where the model changes could be rejected or fail.
2. Massive View Controllers -
It's really easy to end up with large view controllers, as soon as in MVC View Controllers are responsible for the view layer (configuration and presentation), controller layer (receiving view actions, observing the model and updating the views) and end up with model layer responsibilities (fetching, transforming, or processing data). Therefore it's really easy to give them many another responsibilities what usually leads them to an unmanageable state.
This makes really hard to track this classes code, even Xcode starts to fails when an swift file gets around 2000 lines. But **the worst part of it is that the entire file is a single class and any mutable state is shared across all parts of it. Factoring the maintenance of state into separate interfaces forces better considerations of data dependencies and limits the potential amount of code that must cooperatively obey rules to ensure consistency.**

#### Good practices to reduce flakiness
1. Code instead of storyboard  
Better control of construction phase and dependencies. When using segues to pass data between controllers we can easily miss optional variables without any warning. Moving away from storyboard we can make the construction ensure that the necessary parameters are passed in. Remembering that is not ideal to avoid storyboard, but in cases like transitions it's a good idea to remove segues and perform them manually. This approach can be used with views to, adding convenience initializers.

2. Reusable code through Extensions
For view controllers it's usual to have a base class with shared functionality. Controllers gain this functionality by subclassing, what is good but has a downside, controllers can inherit from only one super view controller. This approach usually leads to what is called `god view controller`: a superclass that contains a lot of responsibilities shared in the project that it often becomes too complex, decreasing maintainability. 
Another way to share data between controllers is to use extensions. A really good approach for extensions is to use Conditional Conformance and protocols, so for example if we have a protocol called `KeyboardPresenter` where we expect controllers to have functions to handle keyboard interactions, we can use an KeyboardPresenter protocol extension when who adopts it is a view controller. Now every controller that adopts KeyboardPresenter also have the observeKeyboard method. This is better than an conventional protocol extension because guarantees that only view controllers adopters will have this capability.

``` swift
protocol KeyboardPresenter {
   func willShowKeyboard()
   func willHideKeyboard()
}

extension KeyboardPresenter where Self: UIViewController {
   func observerKeyboard() { ...
}
```

3. Reusing code with Child View Controllers