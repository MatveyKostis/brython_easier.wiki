# A Documentary for brython_easier

Brython_easier is a Python wrapper library for Brython that simplifies browser interactions in Python. It provides utilities for managing localStorage, manipulating HTML elements, handling timers, binding events, and processing form inputs.

## LocalStorageManager

The `LocalStorageManager` class provides a comprehensive interface for working with browser's localStorage using JSON for storing and retrieving data.

### Methods

#### __init__(storage_name=None)
Initializes the manager, binding it to a specific storage.
- `storage_name`: Name of the JSON store in localStorage

#### set_storage(storage_name)
Sets the storage name for all operations.
- `storage_name`: Name of the JSON store in localStorage
- Returns: `self` for method chaining

#### get(key, default=None)
Returns a value by key from storage.
- `key`: Key to get value for
- `default`: Default value if key not found
- Returns: Value from storage or default

#### set(key, value)
Sets a value by key in storage.
- `key`: Key to set value for
- `value`: Value to set
- Returns: `self` for method chaining

#### update(new_data)
Updates storage with new data.
- `new_data`: Dictionary with new data
- Returns: `self` for method chaining

#### delete(key)
Deletes a value by key from storage.
- `key`: Key to delete
- Returns: `self` for method chaining

#### clear_data()
Clears all contents of storage.
- Returns: `self` for method chaining

#### remove_storage()
Completely removes storage from localStorage.
- Returns: `self` for method chaining

#### get_all()
Returns all contents of storage.
- Returns: Data from storage

#### append_to_list(key, value)
Adds a value to a list stored at the specified key.
- `key`: List key
- `value`: Value to add
- Returns: `self` for method chaining

#### increment(key, amount=1)
Increases the value at the key by the specified amount.
- `key`: Counter key
- `amount`: Increment amount
- Returns: `self` for method chaining

#### keys()
Returns a list of keys in storage.
- Returns: List of keys

#### has_key(key)
Checks if a key exists in storage.
- `key`: Key to check
- Returns: Boolean

#### get_int(key, default=0)
Gets a value as an integer.
- `key`: Key to get value for
- `default`: Default value if key not found or conversion fails
- Returns: Integer value

#### get_float(key, default=0.0)
Gets a value as a floating point number.
- `key`: Key to get value for
- `default`: Default value if key not found or conversion fails
- Returns: Float value

#### get_bool(key, default=False)
Gets a value as a boolean.
- `key`: Key to get value for
- `default`: Default value if key not found or conversion fails
- Returns: Boolean value

#### get_str(key, default="")
Gets a value as a string.
- `key`: Key to get value for
- `default`: Default value if key not found
- Returns: String value

#### exists()
Checks if storage exists.
- Returns: Boolean

#### size()
Returns the number of items in the storage.
- Returns: Integer

#### get_or_create(key, default_value)
Gets a value by key or creates it if it doesn't exist.
- `key`: Key to get or create
- `default_value`: Value to set if key doesn't exist
- Returns: Value from storage or default_value

#### toggle_bool(key)
Toggles a boolean value by key.
- `key`: Key to toggle
- Returns: New boolean value

#### merge_objects(key, new_data)
Merges an object at the specified key with new_data.
- `key`: Key containing the object
- `new_data`: Data to merge with
- Returns: `self` for method chaining

## HTML_Elements

The `HTML_Elements` class provides methods for manipulating HTML elements in the DOM.

### Methods

#### getText(query)
Returns the text content of an element.
- `query`: A CSS selector (like a class starting with ".", or an id starting with "#")
- Returns: Text content of the element

#### getHTML(query)
Returns the HTML content of an element.
- `query`: A CSS selector
- Returns: HTML content of the element

#### setHTML(query, html)
Sets the HTML content of an element.
- `query`: A CSS selector
- `html`: HTML content to set

#### setText(query, text)
Sets the text content of an element.
- `query`: A CSS selector
- `text`: Text content to set

#### createElement(tag, text, src=None, class_ok=None)
Creates an HTML element and appends it to the document body.
- `tag`: HTML tag name
- `text`: Text content of the element
- `src`: Source attribute (optional, useful for images)
- `class_ok`: CSS class (optional)
- Returns: The created element

#### addStyle(name, value, id_class)
Adds a style property to an element.
- `name`: Style property name
- `value`: Style property value
- `id_class`: CSS selector for the element

#### getElement(query)
Returns an element from the DOM.
- `query`: A CSS selector
- Returns: DOM element

#### removeElement(query)
Removes an element from the DOM.
- `query`: A CSS selector

## Timers

The `Timers` class provides methods for executing functions after a delay or at intervals.

### Methods

#### set_timeout_seconds(func, seconds)
Sets a function to be called after a specified number of seconds.
- `func`: Function to be called
- `seconds`: Number of seconds to wait

#### set_timeout_minutes(func, minutes)
Sets a function to be called after a specified number of minutes.
- `func`: Function to be called
- `minutes`: Number of minutes to wait

#### set_timeout_hours(func, hours)
Sets a function to be called after a specified number of hours.
- `func`: Function to be called
- `hours`: Number of hours to wait

#### set_interval_seconds(func, seconds)
Sets a function to be called repeatedly at specified intervals in seconds.
- `func`: Function to be called
- `seconds`: Number of seconds between calls
- Returns: Interval ID that can be used to clear the interval

#### set_interval_minutes(func, minutes)
Sets a function to be called repeatedly at specified intervals in minutes.
- `func`: Function to be called
- `minutes`: Number of minutes between calls
- Returns: Interval ID

#### set_interval_hours(func, hours)
Sets a function to be called repeatedly at specified intervals in hours.
- `func`: Function to be called
- `hours`: Number of hours between calls
- Returns: Interval ID

#### clear_interval(interval)
Clears an interval.
- `interval`: Interval ID to clear

#### set_timeout_decorator(type, time)
Creates a decorator that sets a timeout for the decorated function.
- `type`: "seconds", "minutes", or "hours"
- `time`: Time value
- Returns: Decorator function

#### set_interval_decorator(type, time)
Creates a decorator that sets an interval for the decorated function.
- `type`: "seconds", "minutes", or "hours"
- `time`: Time value
- Returns: Decorator function

## Bind

The `Bind` class provides methods for binding event handlers to DOM elements.

### Methods

#### bind(query, event_name)
Creates a decorator that binds the decorated function to an event on an element.
- `query`: CSS selector for the element
- `event_name`: Name of the event (e.g., "click")
- Returns: Decorator function

#### keyboard_reaction()
Creates a decorator that binds the decorated function to keyboard events.
- Returns: Decorator function that passes the pressed key to the decorated function

## Input_Handle

The `Input_Handle` class provides methods for handling form inputs.

### Methods

#### handle_checkbox(query)
Creates a decorator that binds the decorated function to the change event of a checkbox.
- `query`: CSS selector for the checkbox
- Returns: Decorator function that passes the checkbox state to the decorated function

#### handle_input(query)
Creates a decorator that binds the decorated function to the input event of a text input.
- `query`: CSS selector for the input
- Returns: Decorator function that passes the input value to the decorated function

#### handle_select(query)
Creates a decorator that binds the decorated function to the change event of a select element.
- `query`: CSS selector for the select
- Returns: Decorator function that passes the selected value to the decorated function

#### handle_button(query)
Creates a decorator that binds the decorated function to the click event of a button.
- `query`: CSS selector for the button
- Returns: Decorator function that passes the button value to the decorated function

#### handle_submit(query)
Creates a decorator that binds the decorated function to the submit event of a form.
- `query`: CSS selector for the form
- Returns: Decorator function that passes the event object to the decorated function

#### handle_reset(query)
Creates a decorator that binds the decorated function to the reset event of a form.
- `query`: CSS selector for the form
- Returns: Decorator function that passes the event object to the decorated function

#### handle_text(query)
Creates a decorator that binds the decorated function to the input event of a text input.
- `query`: CSS selector for the input
- Returns: Decorator function that passes the input value to the decorated function

#### handle_email(query)
Creates a decorator that binds the decorated function to the input event of an email input.
- `query`: CSS selector for the input
- Returns: Decorator function that passes the input value to the decorated function

## Brython_etc

The `Brython_etc` class provides miscellaneous utilities for browser interaction.

### Methods

#### redirect(url)
Redirects the browser to a given URL.
- `url`: URL to redirect to

#### alert(message)
Displays an alert dialog with a message.
- `message`: Message to display

#### ask(message)
Displays a confirmation dialog with a message.
- `message`: Message to display
- Returns: Boolean indicating whether the user clicked OK

#### prompt(message)
Displays a prompt dialog with a message.
- `message`: Message to display
- Returns: String entered by the user

#### open(url=None)
Opens a new browser window or tab.
- `url`: URL to open (optional, defaults to a "rickroll" if not provided)

#### get_window_size()
Returns the size of the browser window.
- Returns: Tuple containing width and height

## Global Instances

The module provides pre-instantiated objects for convenience:

- `localstorage`: Instance of `LocalStorageManager`
- `html`: Instance of `HTML_Elements`
- `timers`: Instance of `Timers`
- `input_handle`: Instance of `Input_Handle`
- `bind`: Instance of `Bind`
- `brython_etc`: Instance of `Brython_etc`

## Usage Examples

### LocalStorageManager

```python
# Set the storage name
localstorage.set_storage("my_app_data")

# Store a value
localstorage.set("username", "john_doe")

# Retrieve a value
username = localstorage.get("username")

# Store complex data
user_data = {
    "name": "John Doe",
    "age": 30,
    "preferences": {
        "theme": "dark",
        "notifications": True
    }
}
localstorage.set("user_data", user_data)

# Update specific values
localstorage.merge_objects("user_data", {"last_login": "2023-01-01"})

# Work with counters
localstorage.increment("visit_count")
visits = localstorage.get_int("visit_count")

# Work with arrays
localstorage.append_to_list("recent_searches", "python brython")
```

### HTML_Elements

```python
# Display some text
html.setText("#status", "Ready")

# Create a new element
button = html.createElement("button", "Click me", class_ok="btn-primary")

# Add styles
html.addStyle("backgroundColor", "#f0f0f0", "#main-container")

# Change HTML content
html.setHTML("#results", "<ul><li>Item 1</li><li>Item 2</li></ul>")
```

### Timers

```python
# Execute a function after 5 seconds
def show_notification():
    html.setText("#notification", "Time's up!")

timers.set_timeout_seconds(show_notification, 5)

# Set up a counter that updates every second
counter = 0
def update_counter():
    global counter
    counter += 1
    html.setText("#counter", str(counter))

interval = timers.set_interval_seconds(update_counter, 1)

# Stop the counter after 10 seconds
def stop_counter():
    timers.clear_interval(interval)
    html.setText("#status", "Counter stopped")

timers.set_timeout_seconds(stop_counter, 10)
```

### Event Binding

```python
# Using the bind decorator
@bind.bind("#submit-button", "click")
def handle_submit(event):
    username = html.getText("#username-input")
    html.setText("#welcome-message", f"Welcome, {username}!")

# Handling keyboard input
@bind.keyboard_reaction()
def handle_keypress(key):
    if key == "Enter":
        handle_submit(None)
    elif key == "Escape":
        html.setText("#username-input", "")
```

### Form Input Handling

```python
# Handle checkbox changes
@input_handle.handle_checkbox("#terms-checkbox")
def on_terms_changed(checked):
    if checked:
        html.setText("#terms-status", "Terms accepted")
    else:
        html.setText("#terms-status", "Please accept terms")

# Handle text input
@input_handle.handle_input("#search-box")
def on_search_input(value):
    if len(value) > 2:
        html.setText("#search-results", f"Searching for: {value}")
    else:
        html.setText("#search-results", "Please enter at least 3 characters")

# Handle form submission
@input_handle.handle_submit("#login-form")
def on_login_submit(event):
    username = html.getText("#username")
    password = html.getText("#password")
    if username and password:
        html.setText("#login-status", "Logging in...")
    else:
        html.setText("#login-status", "Username and password required")
```

### Browser Utilities

```python
# Show an alert
brython_etc.alert("Welcome to my app!")

# Ask for confirmation
if brython_etc.ask("Do you want to continue?"):
    # User clicked OK
    html.setText("#status", "Continuing...")
else:
    # User clicked Cancel
    html.setText("#status", "Operation cancelled")

# Get user input
name = brython_etc.prompt("What's your name?")
html.setText("#greeting", f"Hello, {name}!")

# Get window dimensions
width, height = brython_etc.get_window_size()
html.setText("#dimensions", f"Window size: {width}x{height}")
```
