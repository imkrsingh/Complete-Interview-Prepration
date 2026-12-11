# D6. Hospital Management and HRMS Schema Patterns

**Interview Answer (Simple):**
Both Hospital Management and HRMS schemas rely on core entity tables, role/department links, and time-bound event tables. In a hospital system, `patients`, `doctors`, and `appointments` form the core, with exclusion constraints or unique slots to prevent double-booking. In an HRMS, `employees`, `departments`, `attendance`, and `payroll` track org hierarchy via a self-referencing `manager_id` and monthly salary records.

**Key Points:**
- **Self-referencing FK**: `employees.manager_id REFERENCES employees(id)` models org charts.
- **Appointment slots**: use `EXCLUDE USING gist` or unique `(doctor_id, slot_time)` to prevent overlaps.
- **Effective dating**: store `effective_from` / `effective_to` on salaries and shifts for history.
- Keep sensitive data (medical notes, salary) in restricted tables with strict role permissions.

**Example:**
```sql
CREATE TABLE employees (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  manager_id BIGINT REFERENCES employees(id)
);
CREATE TABLE appointments (
  id BIGSERIAL PRIMARY KEY,
  doctor_id BIGINT REFERENCES doctors(id),
  slot_time TIMESTAMPTZ NOT NULL,
  UNIQUE (doctor_id, slot_time)
);
```

**Hindi Summary:**
Hospital aur HRMS schemas mein core entities ke saath time-based records (appointments, attendance) aur hierarchy (`manager_id` self-reference) hoti hai. Double-booking rokne ke liye unique slot ya exclusion constraint lagate hain.
