# iOS nice features

This pages store some features that were seen and kept here to future research and implementation.

### Features
- State Restoration:  <br>


Part of storyboard system. To restore a controller you should set the `Restoration ID` in controller's Identity Inspector in your Storyboard.  
In AppDelegate `shouldSaveApplicationState` and `shouldStoreApplicationState` must be implemented returning `true | YES`.  
Restoring the last shown controller is very nice but that controller will have to restore some information, like some model `ID` or `key` that can be used to fetch API or fetch CoreData saved objects for example. This info can be stored and restored overriding `decodeRestorableState` and `encodeRestorableState`. Example:  
```Swift
override func encodeRestorableState(with coder: NSCoder) {
    super.encodeRestorableState(with: coder)
    coder.encode(model.ID, forKey: .modelID)
}

override func decodeRestorableState(with coder: NSCoder) {
super.decodeRestorableState(with: coder)
    If let id = coder.decodeObject(forKey: .modelID) as? Int {
        self.model = Store.shared.item(withID: id)
    } else {
        //do something - maybe fetch item again..
    }
}
```
 
### Concepts
- View Controller Composition:  <br>

Creation of dedicated view controllers for each part of the UI. This way we avoid massive view controllers with hard to understand and complex pieces of code.

Example: ContactsViewControler with a search, list and footer. Content could be set all inside `viewDidLoad`.
``` Swift
class ContactsViewControler: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        // Setup search
        ...

        // Setup list
        ...

        // Setup footer
        ...
    }
}
```
Or in dedicated funcs.

``` Swift
class ContactsViewControler: UIViewController {
    func setupSearch() {
        ...
    }

    func setupList() {
        ...
    }

    func setupFooter() {
        ...
    }
}
```
Child controllers.
``` Swift
class StoreViewController: UIViewController {
    private let header = HeaderViewController()
    private let productList = ProductListViewController()
    private let actions = ActionsViewController()

    override func viewDidLoad() {
        super.viewDidLoad()
        // add child view controllers
    }
}
```