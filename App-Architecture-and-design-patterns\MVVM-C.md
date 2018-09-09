Aims to improve upon MVC moving all model-related tasks (updating, observing for changes, transforming for display) out of the controller layer into a new layer called view-models.

View model sit between view and model, adding another layer to common MVC.

The purpose of this layer is:
1. To encourage structuring the relationship between model and the view as a pipeline of transformations. 
2. To provide an interface that is independent of the application framework but represents the views presentation state.

“Together, these points address two of the biggest criticisms of MVC. The first reduces the responsibilities of view controllers by moving model-related observation and transformation tasks out of the controller layer. The second provides a clean interface to a scene’s view state that can be tested independent of the application framework — as opposed to MVC’s integrated testing.”

Excerpt From: Chris Eidhof. “App Architecture.” iBooks. 

To keep the view in sync with view model it needs some way of binding (any mechanism to keep properties on both objects equal all time). The view controller constructs this bindings between view model and view.

##### +C - Coordinator
MVVM can contain a coordinator component to relieve view controller from two additional responsibilities: `a.` managing the presentation of other view controllers, and `b.` mediating communication of model data between view controllers.
The coordinator is in charge of managing the view controller hierarchy so that view model and view controllers only need to be concerned about their only scene.
Besides that coordinators bring more control to app window's view controller stack, because we are able to create custom navigations from one view controller to another and then remove the last one from the stack manually. Improving the stack size and memory management. For example if you need an login view controller that presents the home modally but don't want to keep login view controller in the stack bottom, you can set window's root controller as home after presenting it, something that we are not able to do using segues.

##### Comparison to MVC
MVVM can be seen as an elaborate version of MVC. It adds coordinator with the navigation resposibilities and model related tasks are handled by view models. Each of them previously in view controllers in MVC.

### Notes
- Construction is similar to MVC: the controller layer has the full knowledge of the program and uses this to construct and connect all components. But there are 3 key differences:
1. View-model must be constructed
2. Bindings between view-model and views must be established
3. The view-model (not controller) owns the model

- To adress the first difference we can have a default view model for each controller and set it after construction in a later point, to be able to keep storyboards and segues. In a scenery with full control of navigation we could pass the view model as an initialization parameter, being able to set a fully customized view model.

#### Connecting Views to Initial Data
In MVVM-C pattern it is the coordinator's responsibility to set the model objects on view-models.
The coordinator itself is constructed in the app delegate in the startup process ensuring that any initially constructed view controllers are provided with data during its construction.
The Coordinator acts as view controller delegate to, handling actions as item selection and navigation and new item creation to update the view model.

“Thus we have the full pipeline of data:

The coordinator sets the initial model objects on the view-model of each view controller.
The view-model combines the set value with other model data and observations.
The view-model transforms the data into the precise format required for the view.
The view controller uses bind(to:) to connect these prepared values to each view.”

Excerpt From: Chris Eidhof. “App Architecture.” iBooks. 

#### Changing the Model
The event loop compared with MVC has an additional view-model layer between view controller and model. So view model is manly responsible for listening to the view controller and changing the model when any actions occur, in other hands it observes the model and send presentation changes to the view controller.

1. Table view sends action
In RxSwift implementation the common tableView(_:commit:forRowAtL) method is incapsulated as an modelDeleted observable event.

2. View Controller changes View Model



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
For example in a media view controller where there's a player we can separate the player logic into a child view controller. Its easier to maintain. Also in a controller with many states we can create a container view and split the logic for each state in a child view controller, what gives as reusable child controllers and prevents the main controller of having to deal with player states as nil videos following the example above.

4. Extracting objects
Most large view controllers have many roles and responsibilities that often can be extracted into separate objects.
Apple distinguish controllers in `a- Coordinating` and `b- Mediating`. `a` is application specific controllers and generally not reusable, like all main controllers used in our apps navigation. `b` otherwise is a reusable object, as the iOS api SafariViewController or even a DataSourceController created to handle this conformance only.

5. Simplifying View Configuration Code
When a view controller is constructing and updating a lot of views it can be helpful to pull this view configuration code out. Especially in `set and forget` cases, where there isn't two way communication. In a complicated cellForRow for example we can move the cell views config code to the cell subclass.

### Conclusion
“MVC is sometimes discussed in disparaging terms by programmers advocating different architectural patterns. Claims against MVC include: view controllers aren’t testable, view controllers grow too large and cumbersome, and data dependencies are difficult to manage. However, after reading this chapter, we hope you’ve seen that while MVC has its own challenges, it is possible to write clear, concise view controllers that include full tests and cleanly manage their data dependencies.”

Excerpt From: Chris Eidhof. “App Architecture.” iBooks.  