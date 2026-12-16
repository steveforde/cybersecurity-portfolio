# Module 2: Python Functions & Built-in Functions

Define functions with `def function_name(param1, param2):` followed by an indented body. Parameters are the variable names in the `def` header (`username`, `current_day_logins`, `average_day_logins`), while arguments are the actual values passed when calling the function (`"ejones"`, `9`, `3`). Store a returned ratio or count in a variable and test it with an `if` statement to flag unusual login spikes.

def analyze_logins(username, current_day_logins, average_day_logins):
    login_ratio = current_day_logins / average_day_logins
    return login_ratio

login_analysis = analyze_logins("ejones", 9, 3)

if login_analysis >= 3:
    print("Alert! This account has more login activity than normal.")

`print()` displays output on the screen and returns `None` (an empty box). If a function only prints and has no `return` statement, assigning its call to a variable stores `None`, and trying math like `double_attempts(4) + 1` raises a `TypeError`. `return` sends a value back to the function call so it can be stored in a variable, used in math, or checked in a condition. Write `return login_ratio` without parentheses after `return`. `return` exits the function immediately, so any code inside the function after `return` does not run.

def show_port():
    print(443)      # Displays 443, returns None

def get_port():
    return 443      # Returns 443 so a variable can store it
    print("Never")  # Skipped because return exited the function

a = show_port()     # None
b = get_port()      # 443

Variables created inside a function (like `role = "Analyst"`) exist only while that function runs (local scope). Trying to read a local variable outside its function raises a `NameError`. Top-level variables live in the global scope, and values returned from a function can be saved into a global variable at the call site.

def assign_role(user_id):
    role = "Analyst"
    return role

assigned_role = assign_role("user_404")
print(assigned_role)  # Analyst

`sorted(iterable)` returns a new sorted list in ascending order without changing the original list; mixing incompatible types (like numbers and strings) raises a `TypeError`. `max(iterable)` and `min(iterable)` return the highest and lowest numeric values in a sequence. `type(obj)` takes one argument at a time and returns its type without printing on its own; calling `result = type(3.14)` prints nothing by itself, and passing multiple comma-separated arguments raises a `TypeError`. Nested calls run from the inside out: in `print(type(max([12, 57, 2])))`, `max(...)` returns `57`, `type(57)` returns `<class 'int'>`, and `print(...)` displays `<class 'int'>`. `print(type(print("Hi")))` prints `Hi` first and then `<class 'NoneType'>` because `print("Hi")` returns `None`.

failed_login_list = [119, 101, 99, 91, 92, 105, 108, 85, 88, 90, 264, 223]
sessions = [12, 2, 32, 19, 57, 22, 14]

print(sorted(failed_login_list))
print(max(failed_login_list))
print(min(sessions))
print(max(sessions) - min(sessions))
print(type("192.168.1.1"), type(443))

Quick Self-Check (Answers in brackets):
1. `x = type(3.14)` -> Prints nothing; `x` holds `<class 'float'>`.
2. Line after `return` inside a function -> Does not run; `return` exits immediately.
3. `print(type(print("Hi")))` -> Prints `Hi`, then `<class 'NoneType'>`.
4. `print(role)` outside `assign_role()` -> `NameError`.