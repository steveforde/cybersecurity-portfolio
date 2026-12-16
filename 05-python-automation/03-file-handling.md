# File Handling in Python (`with open()`)

Use `with open("path/to/file.txt", "r", encoding="utf-8") as file:` to read files safely and close them automatically.

```python
from pathlib import Path

log_path = Path("sample_auth.log")
report_path = Path("failed_login_report.txt")
failed_counts = {}

try:
    with log_path.open("r", encoding="utf-8") as file:
        for line in file:
            parts = line.strip().split()
            record = {}

            for item in parts:
                if "=" in item:
                    key, value = item.split("=", 1)
                    record[key] = value

            if record.get("status") == "FAILED":
                username = record.get("user", "unknown")
                failed_counts[username] = failed_counts.get(username, 0) + 1

    with report_path.open("w", encoding="utf-8") as out:
        out.write("Failed Login Summary\n")
        out.write("--------------------\n")
        for user, count in failed_counts.items():
            out.write(f"{user}: {count}\n")

    print(f"Report written to {report_path}")

except FileNotFoundError:
    print(f"Log file not found: {log_path}")
```

### How It Works
* **`with open()` / `Path.open()`:** Opens the file as a context manager so Python closes it automatically when the block finishes—even if an error happens halfway through.
* **Modes (`"r"` vs. `"w"`):** `"r"` opens a file for reading; `"w"` opens it for writing (and creates or overwrites the file).
* **Iterating line by line (`for line in file:`):** Reads one line at a time instead of loading a huge log file into memory all at once.
* **Safe lookups & `try / except FileNotFoundError`:** `.get()` avoids `KeyError` on malformed lines, and `FileNotFoundError` prints a clear message instead of crashing if the file is missing.