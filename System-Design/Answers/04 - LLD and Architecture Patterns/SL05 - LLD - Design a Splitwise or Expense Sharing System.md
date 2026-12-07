# SL05. LLD - Design a Splitwise or Expense Sharing System

**Interview Answer (Simple):**
**Splitwise** tests your ability to model balances cleanly and apply **Strategy Pattern** for split types:
- **Entities:** `User`, `Group`, `Expense` (`paidBy`, `amount`, `splits[]`, `splitType`), and a `BalanceSheet` (`Map<userA, Map<userB, amount>>`).
- **Split Strategies:** Implement a `SplitStrategy` interface for **EQUAL** (`amount / n`), **EXACT** (must sum to total), and **PERCENTAGE** (must sum to 100%).
- **Debt Simplification (Bonus!):** Minimize the number of transactions in a group by calculating each user's **net balance** (`totalPaid - totalOwed`), then greedily matching the biggest debtor with the biggest creditor using two heaps/sorted arrays.

**Key Points:**
- **Money Precision:** Always store amounts in **integer paise/cents** (e.g., `10050` for ₹100.50), never floating-point `0.1 + 0.2`!
- **Validation:** Every `Expense` creation validates that splits sum up to `totalAmount` before updating the `BalanceSheet`.

**Example:**
```ts
// Net balances: Alice +300, Bob -100, Charlie -200
// Simplified settlement: Bob pays Alice 100; Charlie pays Alice 200 (2 txns instead of 3+)
```

**Hindi Summary:**
Splitwise LLD mein `EQUAL`, `EXACT` aur `PERCENT` splits ke liye **Strategy Pattern** use karte hain, paise integer cents/paise mein store karte hain, aur **Simplify Debts** ke liye net balances ko greedy heap/two-pointer se settle karte hain.
