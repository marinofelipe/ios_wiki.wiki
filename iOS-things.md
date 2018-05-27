# iOS nice features

This pages store some features that were seen and kept here to future research and implementation.

### [Features](https://github.com/marinofelipe/personal_todo_management/wiki/iOS-Things%5CFeatures)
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