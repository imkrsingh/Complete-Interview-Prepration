# PC04. Exception Handling (try-except-else-finally and Custom Exceptions)

**Interview Answer (Simple):**
Python's `try-except-else-finally` block separates error-prone code (`try`), error handling (`except`), code that should run only when no exception occurred (`else`), and guaranteed cleanup (`finally`). Putting success-path logic in `else` instead of `try` prevents accidentally catching exceptions raised by follow-up code, while `finally` always executes even if an exception is raised or a `return` statement is hit. For domain-specific errors, you should define custom exceptions by subclassing `Exception` (never `BaseException`) and re-raise with `raise ... from err` to preserve the original traceback context.

**Key Points:**
- **Clause Execution Order:** `try` runs first → `except` runs only if a matching exception occurs → `else` runs only if `try` succeeded with no exception → `finally` always runs for cleanup.
- **Why `else` Matters:** Keeps the `try` block minimal so you don't mask unexpected bugs in post-success code.
- **Exception Chaining:** Use `raise CustomError("msg") from orig` to preserve `__cause__`, or bare `raise` inside `except` to re-raise without altering the traceback.
- **Custom Exceptions:** Subclass `Exception` (not `BaseException`, so `KeyboardInterrupt`/`SystemExit` aren't caught) and attach helpful context attributes if needed.

**Example:**
```python
class PaymentError(Exception):
    def __init__(self, message: str, order_id: int) -> None:
        super().__init__(message)
        self.order_id = order_id

def parse_amount(raw: str) -> int:
    try:
        value = int(raw)
    except ValueError as err:
        raise PaymentError("Invalid amount format", order_id=101) from err
    else:
        # Runs only if int(raw) succeeded
        return value * 100
    finally:
        print("Cleanup: audit log flushed")

print(parse_amount("25"))
# Cleanup: audit log flushed
# 2500

try:
    parse_amount("abc")
except PaymentError as e:
    print(f"Error for order {e.order_id}: {e} | cause={type(e.__cause__).__name__}")
# Cleanup: audit log flushed
# Error for order 101: Invalid amount format | cause=ValueError
```

**Hindi Summary:**
`try` mein risky code likhte hain, `except` error handle karta hai, `else` tabhi chalta hai jab `try` bina error ke pass ho, aur `finally` cleanup ke liye hamesha chalta hai. Custom exceptions hamesha `Exception` se inherit karne chahiye aur original error context bachane ke liye `raise ... from err` use karna chahiye.
