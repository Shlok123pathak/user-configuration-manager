# User Configuration Manager

A beginner Python project that manages user settings using dictionaries.

## Features

- Add a new setting
- Update an existing setting
- Delete a setting
- View all settings

## Concepts Used

- Python functions
- Dictionaries
- Tuples
- String methods
- Conditional statements
- Loops
- f-strings

## Example

```python
settings = {
    "theme": "dark",
    "notifications": "enabled"
}

add_setting(settings, ("volume", "high"))
update_setting(settings, ("theme", "light"))
delete_setting(settings, "notifications")
print(view_settings(settings))
```

## Author

Shlok Pathak