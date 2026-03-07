# TEST_SUITE_TEMPLATE.md — Manual Test Suite (PlanningPoker)

> **Fill this file during the lab.**  
> Do not modify the implementation code.

## Group Info

- **Date:** 2026-03-07
- **Members:**
  - Gianluca Fabris

---

## Program Under Test (PUT)

- **Repository / Folder:**  
- **File:** `planning_poker.py`  
- **Method:** `identify_extremes(estimates)`

### Short description (in your own words)

given an array of tuple e.g. `estimates = [("Alice", 5), ("Bob", 3), ("Charlie", 8)]` the method `identify_extremes(estimates)` should return the names with min and max number

---

## Assumptions / Preconditions

List any assumptions you are making about inputs or environment (if none, write “None”).

-  tuple are in this format `("Alice", 5)`
-  a person can vote only once

---

## Test Suite

Fill the table below. Add more rows if needed.

> **Inputs format suggestion:** represent estimates as a list of pairs, e.g.  
> `[("Alice", 5), ("Bob", 3), ("Charlie", 8)]`

| ID   | Description | Preconditions | Inputs | Expected Output | Observed Output | Outcome (Pass/Fail) | Notes |
|------|------------|--------------|--------|-----------------|----------------|---------------------|------|
| TC01 | tie |  | `[("A", 1), ("C", 2), ("B", 1), ("D", 3)]` | `["A", "D"]` or `["B", "D"]` | `["B", "D"]` | Pass |  |
| TC02 | empty |  | `[]` | `[]` | exception | fail |  |
| TC03 | one |  | `[("A", 1)]` | `["A", "A"]` | exception | fail |  |
| ...  |  |  |  |  |  |  |  |
| TCN  |  |  |  |  |  |  |  |

---

## Notes on Oracles (Expected Output)

Explain briefly how you decided the expected outputs (your “oracle”):

-  based on description

---

## Reflection (short)

Answer briefly (5–10 lines total):

1. What guided your choice of test cases?
   test the boundary conditions with the fewest TC (TC01 -> non ordered tuples and tie, TC02 and TC03 -> extreme cases)
2. How confident are you in the method after running (or reasoning about) your test suite?
   it could be improved by changing the method `identify_extremes(estimates)` with
   ```
   def identify_extremes(self, estimates: List[Estimate]) -> List[str]:
        if not estimates:
            return []

        lowest_estimate = estimates[0]
        highest_estimate = estimates[0]

        for estimate in estimates[1:]:
            if estimate.getEstimate() > highest_estimate.getEstimate():
                highest_estimate = estimate
            elif estimate.getEstimate() < lowest_estimate.getEstimate():
                lowest_estimate = estimate

        return [
            lowest_estimate.getDeveloper(),
            highest_estimate.getDeveloper()
        ]
   ```
4. What would you test next if you had more time?
   - wrong format `[(1, "A"), (2, "B")]`
   - same person twice `[("A", 1), ("A", 2)]`
