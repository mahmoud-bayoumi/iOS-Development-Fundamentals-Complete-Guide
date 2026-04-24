# 📱 iOS Swift — Complete Study Guide & Interview Questions

> A comprehensive reference covering Swift fundamentals, UIKit components, data persistence, and networking for iOS development interviews and revision.

---

## 📚 Table of Contents

1. [Introduction](#introduction)
2. [Constants and Variables](#constants-and-variables)
3. [Type Annotation](#type-annotation)
4. [Data Types](#data-types)
5. [Classes & Structures](#classes--structures)
6. [Subscripts](#subscripts)
7. [Properties](#properties)
8. [Inheritance](#inheritance)
9. [Initialization & Deinitialization](#initialization--deinitialization)
10. [Closures](#closures)
11. [Protocols](#protocols)
12. [Delegation](#delegation)
13. [Enumerations](#enumerations)
14. [Extensions](#extensions)
15. [Access Control](#access-control)
16. [Custom UITableViewCell](#custom-uitableviewcell)
17. [UICollectionViewController](#uicollectionviewcontroller)
18. [UIScrollView](#uiscrollview)
19. [Singleton Design Pattern](#singleton-design-pattern)
20. [UIPageViewController](#uipageviewcontroller)
21. [UIImagePickerController](#uiimagepickercontroller)
22. [SQLite](#sqlite)
23. [Networking using URLSession](#networking-using-urlsession)
24. [NetworkActivityIndicator](#networkactivityindicator)
25. [Core Data](#core-data)
26. [Interview Questions & Answers](#-interview-questions--answers)

---

## Introduction

Swift is a powerful, modern programming language developed by Apple, introduced by **Chris Lattner at WWDC 2014**. It reached version 1.0 in September 2014 and version 2.0 in 2015.

**Why Swift?**
- Faster than Objective-C and Python
- Safe by design (type safety, optionals)
- Modern syntax with support for closures, tuples, and generics
- Interoperable with Objective-C

---

## Constants and Variables

```swift
let maximumLoginAttempts = 10   // Constant — cannot be changed
var currentLoginAttempt = 0     // Variable — can be changed
```

- `let` declares a **constant**: its value cannot be changed after it is set.
- `var` declares a **variable**: its value can be changed at any time.
- Variable/constant names can include Unicode characters but **cannot start with a number**.

---

## Type Annotation

Type annotations explicitly specify the type of a variable or constant.

```swift
var welcomeMessage: String
var age: Int = 25
let pi: Double = 3.14159
```

Swift also supports **type inference**, meaning you don't always need to write the type explicitly:

```swift
let inferredInt = 42       // inferred as Int
let inferredDouble = 3.14  // inferred as Double
```

---

## Data Types

### Main Types

| Type | Description | Example |
|------|-------------|---------|
| `Int` | Platform-native signed integer | `var count: Int = 10` |
| `UInt` | Unsigned integer (non-negative) | `var count: UInt = 10` |
| `Double` | 64-bit floating point, 15+ decimal digits | `var pi: Double = 3.14159` |
| `Float` | 32-bit floating point, ~6 decimal digits | `var ratio: Float = 1.5` |
| `Bool` | Boolean true/false | `var isLoggedIn: Bool = false` |
| `String` | A collection of characters | `var name: String = "Swift"` |

### Difference Between `Int` and `UInt`

| | `Int` | `UInt` |
|--|-------|--------|
| Sign | Signed (positive & negative) | Unsigned (non-negative only) |
| Range (64-bit) | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | 0 to 18,446,744,073,709,551,615 |
| Use case | General purpose counting | When values are guaranteed non-negative |

> **Note:** Apple recommends using `Int` even when values are non-negative, for consistency and interoperability.

### Difference Between `Bool` and `Boolean`

- **`Bool`** is Swift's native boolean type, storing `true` or `false`.
- **`Boolean`** does not exist as a distinct Swift type — it was an Objective-C concept (`BOOL` in ObjC uses `YES`/`NO`).
- In Swift, `Bool` is the only boolean type; bridging to ObjC converts it automatically.

### Strings

```swift
var greeting = "Hello"
greeting += ", World"                    // Concatenation
let name = "Swift"
let message = "Welcome to \(name)!"     // String interpolation
let length = greeting.count             // Character count
```

- Supports `+` concatenation, `\()` interpolation, and `.count` for length.
- Strings in Swift are value types (copied on assignment).

### Tuples

Tuples group multiple values of **different types** into a single compound value.

```swift
let httpResponse = (statusCode: 200, description: "OK")
print(httpResponse.statusCode)    // 200
print(httpResponse.description)   // OK

// Decomposition
let (code, message) = httpResponse
```

### Arrays

An ordered collection of values of the same type.

```swift
var fruits: [String] = ["Apple", "Banana", "Cherry"]
fruits.append("Date")
fruits.remove(at: 0)
print(fruits.count)
```

### Dictionary

An unordered collection of key-value pairs.

```swift
var capitals: [String: String] = ["Egypt": "Cairo", "France": "Paris"]
capitals["Germany"] = "Berlin"
print(capitals["Egypt"] ?? "Unknown")
```

---

## Classes & Structures

Both classes and structures can define **properties**, **methods**, **subscripts**, and **initializers**.

### Key Differences

| Feature | Class | Structure |
|---------|-------|-----------|
| Type | Reference type | Value type |
| Inheritance | ✅ Supported | ❌ Not supported |
| Deinitializer | ✅ `deinit` available | ❌ Not available |
| Type casting | ✅ Supported | ❌ Not supported |
| Copying | Shared reference | Full copy |

```swift
// Structure — value type
struct Point {
    var x: Double
    var y: Double
}

// Class — reference type
class Animal {
    var name: String
    init(name: String) { self.name = name }
}

let a1 = Animal(name: "Cat")
let a2 = a1       // a2 points to the SAME object
a2.name = "Dog"
print(a1.name)    // "Dog" — both changed
```

---

## Subscripts

Subscripts allow you to access members of a collection, list, or sequence using bracket syntax `[]`.

```swift
struct Matrix {
    var grid: [[Int]]
    subscript(row: Int, col: Int) -> Int {
        return grid[row][col]
    }
}

let matrix = Matrix(grid: [[1, 2], [3, 4]])
print(matrix[0, 1])  // 2
```

- Classes, structures, and enumerations can all define subscripts.
- A type can define multiple subscripts (subscript overloading).

---

## Properties

### Stored Properties

Store a constant or variable value as part of an instance.

```swift
struct FixedLengthRange {
    var firstValue: Int
    let length: Int
}
```

### Lazy Stored Property

Calculated only when **first accessed**. Useful for expensive initialization.

```swift
class DataManager {
    lazy var database = DatabaseLoader()  // Not initialized until first use
}
```

> Must be declared with `var` because their initial value is set after initialization.

### Computed Property

Does not store a value — instead provides a **getter** and optional **setter**.

```swift
struct Rectangle {
    var width: Double
    var height: Double
    var area: Double {
        get { return width * height }
    }
}
```

### Property Observers

Observe and respond to changes in a property's value.

```swift
var score: Int = 0 {
    willSet(newScore) {
        print("About to set score to \(newScore)")
    }
    didSet {
        if score > 100 { score = 100 }
    }
}
```

- `willSet` — called **before** the value is stored.
- `didSet` — called **after** the value is stored.

---

## Inheritance

A class can **inherit** methods, properties, and other characteristics from another class.

```swift
class Vehicle {
    var speed: Int = 0
    func describe() -> String { return "Speed: \(speed)" }
}

class Car: Vehicle {
    var gear: Int = 1
    override func describe() -> String {
        return super.describe() + ", Gear: \(gear)"
    }
}
```

### Overriding Methods

Use the `override` keyword to provide a new implementation of an inherited method.

### Overriding Properties

You can override an inherited property to provide a custom getter/setter or add observers.

```swift
class ElectricCar: Car {
    override var speed: Int {
        didSet { print("Electric car speed changed to \(speed)") }
    }
}
```

### Preventing Overriding

Use the `final` keyword to prevent a method, property, or subscript from being overridden.

```swift
final class Singleton { }  // Cannot be subclassed
```

---

## Initialization & Deinitialization

### Initializers

Set up an instance's initial state before it can be used.

```swift
class Person {
    var name: String
    var age: Int
    
    init(name: String, age: Int) {
        self.name = name
        self.age = age
    }
    
    convenience init(name: String) {
        self.init(name: name, age: 0)
    }
}
```

- **Designated initializers**: Primary initializer, fully initializes all properties.
- **Convenience initializers**: Secondary initializers that call a designated initializer.

### Deinitialization

`deinit` is called automatically before a class instance is deallocated. **Only available for classes.**

```swift
class FileHandler {
    deinit {
        print("FileHandler is being deallocated — closing files")
    }
}
```

---

## Closures

Self-contained blocks of functionality that can be passed around and used in code. Similar to lambdas or anonymous functions in other languages.

```swift
// Full syntax
let multiply: (Int, Int) -> Int = { (a: Int, b: Int) -> Int in
    return a * b
}

// Shorthand
let add: (Int, Int) -> Int = { $0 + $1 }

// Trailing closure
let numbers = [3, 1, 4, 1, 5]
let sorted = numbers.sorted { $0 < $1 }
```

- Closures **capture** references to variables and constants from their surrounding context.
- Used extensively with `map`, `filter`, `reduce`, and completion handlers.

---

## Protocols

A **blueprint** of methods, properties, and other requirements. Types that adopt a protocol must conform to it.

```swift
protocol Describable {
    var description: String { get }
    func describe()
}

struct Car: Describable {
    var description: String = "A fast car"
    func describe() { print(description) }
}
```

- Protocols can be adopted by **classes, structs, and enumerations**.
- Swift supports **protocol-oriented programming** as a core paradigm.

---

## Delegation

A design pattern where one object acts **on behalf of** or in coordination with another object.

```swift
protocol TaskDelegate: AnyObject {
    func taskDidComplete(result: String)
}

class TaskRunner {
    weak var delegate: TaskDelegate?
    
    func run() {
        // ... perform task ...
        delegate?.taskDidComplete(result: "Success")
    }
}

class ViewController: TaskDelegate {
    func taskDidComplete(result: String) {
        print("Task completed: \(result)")
    }
}
```

> Always declare the delegate property as `weak` to avoid retain cycles.

---

## Enumerations

Define a common type for a group of related values.

```swift
enum Direction {
    case north, south, east, west
}

enum Planet: Int {
    case mercury = 1, venus, earth, mars
}

let home = Planet.earth
print(home.rawValue)  // 3
```

- Enumerations in Swift are **first-class types**.
- Can have **raw values** (Int, String, etc.) and **associated values**.
- Can include **methods** and **computed properties**.

---

## Extensions

Add new functionality to an **existing type** — even without access to the original source code.

```swift
extension String {
    var isEmail: Bool {
        return self.contains("@")
    }
    
    func repeated(_ times: Int) -> String {
        return String(repeating: self, count: times)
    }
}

print("test@mail.com".isEmail)  // true
print("Hi ".repeated(3))        // "Hi Hi Hi "
```

- Extensions can add computed properties, methods, and initializers.
- Extensions **cannot** add stored properties or override existing functionality.

---

## Access Control

Controls the visibility of code across files and modules.

| Level | Description |
|-------|-------------|
| `open` | Accessible and subclassable from any module |
| `public` | Accessible from any module, but not subclassable externally |
| `internal` | Accessible within the same module (default) |
| `fileprivate` | Accessible within the same source file |
| `private` | Accessible within the enclosing declaration only |

```swift
public class APIClient {
    private var apiKey: String = "secret"
    internal func fetchData() { }
    fileprivate func helper() { }
}
```

---

## Custom UITableViewCell

Used to create custom layouts for table rows beyond the default styles.

```swift
class ProfileCell: UITableViewCell {
    @IBOutlet weak var avatarImageView: UIImageView!
    @IBOutlet weak var nameLabel: UILabel!
    @IBOutlet weak var subtitleLabel: UILabel!
    
    func configure(with user: User) {
        nameLabel.text = user.name
        subtitleLabel.text = user.email
    }
}

// In UITableViewDataSource:
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = tableView.dequeueReusableCell(withIdentifier: "ProfileCell", for: indexPath) as! ProfileCell
    cell.configure(with: users[indexPath.row])
    return cell
}
```

- Use **prototype cells** in Interface Builder for custom layouts.
- Always call `dequeueReusableCell` for memory efficiency.

---

## UICollectionViewController

Manages a collection of data items displayed in a customizable **grid or flow layout**.

```swift
class PhotosViewController: UICollectionViewController {
    let photos = ["photo1", "photo2", "photo3"]
    
    override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return photos.count
    }
    
    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "PhotoCell", for: indexPath) as! PhotoCell
        cell.imageView.image = UIImage(named: photos[indexPath.item])
        return cell
    }
}
```

- Highly flexible — supports **custom layouts** beyond the default flow layout.
- Ideal for photo galleries, grids, carousels, etc.

---

## UIScrollView

Enables viewing content that is **larger than the device screen**.

```swift
let scrollView = UIScrollView(frame: view.bounds)
let contentView = UIView(frame: CGRect(x: 0, y: 0, width: view.bounds.width, height: 1200))
scrollView.contentSize = contentView.frame.size
scrollView.addSubview(contentView)
view.addSubview(scrollView)
```

- Set `contentSize` to define the scrollable area.
- Supports zooming via `minimumZoomScale` and `maximumZoomScale`.
- `UITableView` and `UICollectionView` both inherit from `UIScrollView`.

---

## Singleton Design Pattern

Ensures a class has **only one instance** accessible globally.

```swift
class NetworkManager {
    static let shared = NetworkManager()
    private init() { }  // Prevent external instantiation
    
    func fetchData(from url: String) { }
}

// Usage
NetworkManager.shared.fetchData(from: "https://api.example.com")
```

**Built-in iOS examples:**
- `UserDefaults.standard`
- `UIApplication.shared`
- `NotificationCenter.default`
- `FileManager.default`

---

## UIPageViewController

A container view controller that manages **page-to-page navigation** using swipe gestures or programmatic control.

```swift
class OnboardingViewController: UIPageViewController, UIPageViewControllerDataSource {
    let pages: [UIViewController] = [Page1VC(), Page2VC(), Page3VC()]
    
    override func viewDidLoad() {
        super.viewDidLoad()
        dataSource = self
        setViewControllers([pages[0]], direction: .forward, animated: false)
    }
    
    func pageViewController(_ pageViewController: UIPageViewController,
                             viewControllerBefore viewController: UIViewController) -> UIViewController? {
        guard let index = pages.firstIndex(of: viewController), index > 0 else { return nil }
        return pages[index - 1]
    }
    
    func pageViewController(_ pageViewController: UIPageViewController,
                             viewControllerAfter viewController: UIViewController) -> UIViewController? {
        guard let index = pages.firstIndex(of: viewController), index < pages.count - 1 else { return nil }
        return pages[index + 1]
    }
}
```

---

## UIImagePickerController

Provides a system UI for **taking photos** with the camera or **selecting images** from the photo library.

```swift
class ViewController: UIViewController, UIImagePickerControllerDelegate, UINavigationControllerDelegate {
    
    func openImagePicker() {
        let picker = UIImagePickerController()
        picker.delegate = self
        picker.sourceType = .photoLibrary  // or .camera
        picker.allowsEditing = true
        present(picker, animated: true)
    }
    
    func imagePickerController(_ picker: UIImagePickerController,
                                didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey: Any]) {
        if let image = info[.editedImage] as? UIImage {
            imageView.image = image
        }
        dismiss(animated: true)
    }
}
```

- Requires conformance to `UIImagePickerControllerDelegate` and `UINavigationControllerDelegate`.
- Must add `NSCameraUsageDescription` and `NSPhotoLibraryUsageDescription` to `Info.plist`.

---

## SQLite

A lightweight, embedded **relational database** engine. Used via the `SQLite3` C API in iOS.

```swift
import SQLite3

var db: OpaquePointer?

// Open database
sqlite3_open("myDatabase.db", &db)

// Create table
let createTable = "CREATE TABLE IF NOT EXISTS Users (id INTEGER PRIMARY KEY, name TEXT);"
sqlite3_exec(db, createTable, nil, nil, nil)

// Insert
let insertSQL = "INSERT INTO Users (name) VALUES ('Ahmed');"
sqlite3_exec(db, insertSQL, nil, nil, nil)

// Query
var statement: OpaquePointer?
sqlite3_prepare_v2(db, "SELECT * FROM Users;", -1, &statement, nil)
while sqlite3_step(statement) == SQLITE_ROW {
    let name = String(cString: sqlite3_column_text(statement, 1))
    print(name)
}
sqlite3_finalize(statement)  // Always finalize to prevent memory leaks
```

**Key API functions:**

| Function | Purpose |
|----------|---------|
| `sqlite3_open()` | Open/create a database |
| `sqlite3_prepare_v2()` | Compile SQL statement |
| `sqlite3_step()` | Execute compiled statement |
| `sqlite3_finalize()` | Release statement resources (prevents leaks) |
| `sqlite3_close()` | Close the database |

---

## Networking using URLSession

`URLSession` is the modern API for making **HTTP requests**, downloading, and uploading data.

```swift
func fetchUsers() {
    guard let url = URL(string: "https://jsonplaceholder.typicode.com/users") else { return }
    
    let task = URLSession.shared.dataTask(with: url) { data, response, error in
        if let error = error {
            print("Error: \(error)")
            return
        }
        
        guard let data = data else { return }
        
        do {
            let users = try JSONDecoder().decode([User].self, from: data)
            
            // ⚠️ Always update UI on the main thread
            DispatchQueue.main.async {
                self.tableView.reloadData()
            }
        } catch {
            print("Decoding error: \(error)")
        }
    }
    task.resume()  // Don't forget to resume!
}
```

**Features of URLSession:**
- Supports background download/upload tasks
- Tasks can be paused and resumed
- Configurable via `URLSessionConfiguration` (`.default`, `.ephemeral`, `.background`)
- Replaces the older `NSURLConnection` API

> **Critical:** Network tasks run on **background threads**. Always dispatch UI updates to `DispatchQueue.main.async`.

---

## NetworkActivityIndicator

A visual spinner in the **status bar** indicating active network requests.

```swift
// Show indicator
UIApplication.shared.isNetworkActivityIndicatorVisible = true

// Hide indicator (when request completes)
UIApplication.shared.isNetworkActivityIndicatorVisible = false
```

> **Note:** `NetworkActivityIndicator` is deprecated as of iOS 13. For iOS 13+, consider using custom loading indicators or third-party libraries.

---

## Core Data

Apple's **object-oriented framework** for managing the model layer and persisting data. Backed by SQLite by default.

### Setup

Enable "Use Core Data" when creating a new Xcode project — this generates a `.xcdatamodeld` file.

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Entity** | Like a database table — defines the data structure |
| **Attribute** | A property of an entity (like a column) |
| **Managed Object** | An instance of an entity |
| **Managed Object Context** | Scratch pad for creating, fetching, and saving objects |
| **Persistent Store Coordinator** | Mediates between the context and the actual store |

### Basic CRUD

```swift
import CoreData

// Access context
let context = (UIApplication.shared.delegate as! AppDelegate).persistentContainer.viewContext

// CREATE
let newUser = User(context: context)
newUser.name = "Ahmed"
newUser.email = "ahmed@example.com"

// SAVE — changes only persist when save() is called
do {
    try context.save()
} catch { print("Save error: \(error)") }

// FETCH
let fetchRequest: NSFetchRequest<User> = User.fetchRequest()
fetchRequest.predicate = NSPredicate(format: "name == %@", "Ahmed")
let users = try? context.fetch(fetchRequest)

// DELETE
if let user = users?.first {
    context.delete(user)
    try? context.save()
}
```

---

## 🎯 Interview Questions & Answers

### Swift Basics

**Q1: What is the difference between `let` and `var` in Swift?**
> `let` declares a constant whose value cannot change after being set. `var` declares a variable whose value can be updated. Swift prefers `let` for safety and clarity — use `var` only when mutation is needed.

**Q2: What is type inference in Swift?**
> Swift's compiler can automatically determine a variable's type from the assigned value, without requiring an explicit type annotation. For example, `let x = 42` infers `x` as `Int`.

**Q3: What are tuples and when would you use them?**
> Tuples group multiple values of different types into a single compound value. They are useful for returning multiple values from a function without defining a custom type, such as `(statusCode: Int, message: String)`.

**Q4: What is the difference between `Int` and `UInt`?**
> `Int` is a signed integer and can hold both positive and negative values. `UInt` is unsigned and only holds non-negative values. Apple recommends using `Int` in most cases for better interoperability.

---

### Classes, Structs & Properties

**Q5: What is the key difference between a class and a struct in Swift?**
> Classes are **reference types** — multiple variables can point to the same object, and changes are reflected everywhere. Structs are **value types** — each assignment creates an independent copy. Classes also support inheritance, type casting, and deinitializers; structs do not.

**Q6: What is a lazy stored property?**
> A lazy property's initial value is not calculated until it is first accessed. It's declared with `lazy var` and is useful for expensive computations or resources that may not always be needed.

**Q7: What is the difference between `willSet` and `didSet`?**
> `willSet` is called **before** a property's value changes — you receive the new value as `newValue`. `didSet` is called **after** the value changes — you receive the old value as `oldValue`. Both are property observers.

**Q8: What is a computed property? How is it different from a stored property?**
> A computed property calculates and returns a value each time it is accessed. It does not store any data itself. A stored property holds a value as part of the instance. Computed properties have a `get` block and optionally a `set` block.

---

### Inheritance & Initialization

**Q9: What does the `override` keyword do?**
> It tells the compiler that a subclass is intentionally providing its own implementation of a method, property, or subscript inherited from its superclass. Without `override`, the compiler reports an error.

**Q10: How do you prevent a class or method from being subclassed/overridden?**
> Use the `final` keyword. `final class` prevents the class from being subclassed. `final func` and `final var` prevent specific methods or properties from being overridden.

**Q11: What is the difference between a designated and a convenience initializer?**
> A **designated initializer** is the primary initializer that fully initializes all properties and calls a superclass initializer. A **convenience initializer** is a secondary, helper initializer that ultimately calls a designated initializer of the same class using `self.init(...)`.

**Q12: What is `deinit` and when is it called?**
> `deinit` is a deinitializer that is automatically called just before a class instance is deallocated. It is only available for classes (not structs). Use it to clean up resources like closing file handles, stopping timers, or removing observers.

---

### Closures, Protocols & Patterns

**Q13: What is a closure in Swift?**
> A closure is a self-contained block of code that can capture and store references to variables and constants from the surrounding context (known as "closing over"). They are similar to lambdas in other languages and are heavily used for callbacks and functional programming patterns.

**Q14: What is a protocol in Swift?**
> A protocol defines a blueprint of methods, properties, or other requirements that a type must implement to conform to it. Protocols enable abstraction and polymorphism in Swift, which forms the basis of Swift's **protocol-oriented programming** paradigm.

**Q15: What is the delegation pattern? Why use `weak` for the delegate?**
> Delegation is a design pattern where one object delegates responsibility to another, using a protocol. The delegate property should be `weak` to prevent a **retain cycle** — if both objects held strong references to each other, neither would ever be deallocated, causing a memory leak.

**Q16: What is an extension? What can and cannot be added?**
> An extension adds new functionality to an existing type. You **can** add computed properties, methods, initializers, and protocol conformances. You **cannot** add stored properties or override existing methods (use a subclass for that).

---

### UI Components

**Q17: What is the Singleton pattern? Give a real iOS example.**
> The Singleton pattern ensures a class has only one instance, accessible via a global access point. In iOS, `UserDefaults.standard`, `UIApplication.shared`, and `FileManager.default` are examples. Implement it with a `static let shared` instance and a `private init()`.

**Q18: What is the difference between `UITableView` and `UICollectionView`?**
> `UITableView` displays data in a **single-column, vertical list** and is simpler to configure. `UICollectionView` is more flexible, supporting **grid, horizontal, and fully custom layouts** via a layout object. For simple lists, prefer `UITableView`; for complex, multi-column, or custom arrangements, use `UICollectionView`.

**Q19: What is `dequeueReusableCell` and why is it important?**
> It retrieves a reusable cell from a pool instead of creating a new one each time. This is critical for performance — without it, the app would create a new cell object for every row, wasting memory and causing slowdowns when scrolling long lists.

**Q20: What delegate protocols does `UIImagePickerController` require?**
> It requires conformance to both `UIImagePickerControllerDelegate` and `UINavigationControllerDelegate`. The image result is received in the `imagePickerController(_:didFinishPickingMediaWithInfo:)` delegate method.

---

### Data & Networking

**Q21: What are the key SQLite API functions in iOS?**
> The core functions are: `sqlite3_open()` to open/create the database, `sqlite3_prepare_v2()` to compile a SQL statement, `sqlite3_step()` to execute it, and `sqlite3_finalize()` to release the statement resources and prevent memory leaks.

**Q22: Why must UI updates in URLSession completion handlers be on the main thread?**
> `URLSession` tasks run on **background threads** by default. UIKit is not thread-safe and must only be updated on the **main thread**. Failing to do so can cause crashes, visual glitches, or unpredictable behavior. Use `DispatchQueue.main.async { }` to dispatch UI updates safely.

**Q23: What is `URLSessionConfiguration` and what options does it offer?**
> It defines the behavior and policies for a `URLSession`. Options include `.default` (persistent cache and credentials), `.ephemeral` (no persistent storage — useful for private browsing), and `.background(withIdentifier:)` (for tasks that should continue even when the app is suspended).

**Q24: What is Core Data and how does it differ from SQLite?**
> Core Data is an **object-oriented framework** for persisting and managing the model layer. It abstracts away the underlying storage (usually SQLite) and lets you work with native Swift objects (entities). Raw SQLite requires writing SQL strings and manually mapping results to objects.

**Q25: What is the Managed Object Context in Core Data?**
> The Managed Object Context (MOC) is the central object used to create, fetch, and delete managed objects. It acts as a scratchpad — changes are not persisted until you explicitly call `context.save()`. Multiple contexts can exist for different threads.

**Q26: What is `UIPageViewController` and what does it need to function?**
> `UIPageViewController` is a container that manages navigation between a sequence of view controllers using swipe gestures. It requires a `dataSource` conforming to `UIPageViewControllerDataSource`, which provides the view controllers before and after the current one.

---

### Access Control

**Q27: What are all the access control levels in Swift and what does each mean?**
> - `private`: Only accessible within the enclosing declaration.
> - `fileprivate`: Accessible within the same source file.
> - `internal`: Accessible within the same module (default).
> - `public`: Accessible from any module, but cannot be subclassed or overridden externally.
> - `open`: Accessible and subclassable from any module.

---

*Happy coding and good luck with your iOS interviews! 🚀*
