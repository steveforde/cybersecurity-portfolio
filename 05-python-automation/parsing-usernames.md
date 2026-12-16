# Parsing Log Lines with Lists, Strings, and Dictionaries

Example format: `user=\<name\> ip=\<ip\> port=\<port\> status=\<result\>`

```python
log_lines = [
    "user=ejones ip=192.168.183.51 port=22 status=FAILED",
    "user=ejones ip=192.168.183.51 port=22 status=FAILED",
    "user=mchen ip=10.0.0.14 port=443 status=SUCCESS",
    "user=ejones ip=192.168.183.51 port=22 status=FAILED",
    "user=sforde ip=172.16.0.9 port=8080 status=SUCCESS",
]

allowed_ports = [22, 80, 443]
failed_attempts_by_user = {}

for line in log_lines:
    parts = line.strip().split()

    record = {}
    for item in parts:
        key, value = item.split("=", 1)
        record[key] = value

    username = record["user"]
    ip = record["ip"]
    port = int(record["port"])
    status = record["status"]

    if port not in allowed_ports:
        print(f"Unusual port {port} from {ip} (user: {username})")

    if status == "FAILED":
        failed_attempts_by_user[username] = failed_attempts_by_user.get(username, 0) + 1

print("\nFailed login counts:", failed_attempts_by_user)

for user, count in failed_attempts_by_user.items():
    if count >= 3:
        print(f"Alert: {user} has {count} failed logins")
```

### What This Covers
* **Lists:** `log_lines` stores sample entries, `allowed_ports` holds expected ports, and `parts` splits each line by spaces.
* **Strings:** `.strip()` cleans whitespace, `.split()` breaks text into parts, `int()` converts the port to a number, and f-strings format output.
* **Dictionaries:** `record` stores parsed fields per line, and `failed_attempts_by_user` counts failed logins per username with `.get(username, 0)`.