#### Some tricks in integration tests

1. Test table view layout looking at how many section/rows the table have.

```swift
let sectionsCount = controller.numberOfSections(in: controller.tableView)
XCTAssertEqual(sectionsCount, 1)
		
let rowsCount = controller.tableView(controller.tableView, numberOfRowsInSection: 0)
XCTAssertEqual(rowsCount, 2)
```

2. Test table view layout using cellForRow
```swift
let firstCell = controller.tableView(controller.tableView, cellForRowAt: IndexPath(row: 0, section: 0))
XCTAssertEqual(firstCell.textLabel?.text == "First cell text")
```

#### Integration tests should explore segues/navigation

