# Python: Conditionals, Loops, and `break`

- **Conditionals (`if` / `else`):** Evaluate a boolean condition (`True` or `False`) and run the matching indented block. Comparison operators (`==`, `<`, `<=`) compare values, and `in` checks list membership.
- **`for` Loops & `range()`:** Repeat a block a set number of times or iterate through each item in a sequence, updating the loop variable automatically.
- **`break`:** Immediately exit the loop when a stop condition is met.
- **`while` Loops:** Repeat while a condition stays `True`; requires initializing the loop variable beforehand and updating it inside the loop.
- **Loop Ordering:** Placing `print(i)` before `if i == 5100:` prints every ID while firing the alert only at `5100`.

```python
# 1. Conditionals (if / else)
ip_address = "192.168.183.51"

if ip_address == "192.168.183.51":
    print("You're logged in.")
else:
    print("Login failed, try again.")


# 2. for loop with range()
connection_attempts = 3

for i in range(connection_attempts):
    print("Connection could not be established")


# 3. for loop over a list with membership check and break
allow_list = [
    "192.168.243.140",
    "192.168.205.12",
    "192.168.151.162",
    "192.168.178.71",
    "192.168.86.232",
    "192.168.3.24",
    "192.168.170.243",
    "192.168.119.173",
]

ip_addresses = [
    "192.168.142.245",
    "192.168.109.50",
    "192.168.86.232",
    "192.168.131.147",
    "192.168.205.12",
    "192.168.200.48",
]

for i in ip_addresses:
    if i in allow_list:
        print("IP address is allowed")
    else:
        print("IP address is not allowed. Further investigation of login activity required")
        break


# 4. while loop (counter)
connection_attempts = 0

while connection_attempts < 3:
    print("Connection could not be established")
    connection_attempts = connection_attempts + 1


# 5. while loop (step by 5 with conditional alert)
i = 5000

while i <= 5150:
    print(i)
    if i == 5100:
        print("Only 10 valid employee ids remaining")
    i = i + 5