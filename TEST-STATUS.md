# Test status

One entry per change of this fork: where to check it, the behavior before and the expected result. A ticked box means
the change was tested by hand.

- [x] **A search from the header starts on the results page (#2)**
  - Where: search box in the page header, on the search results page.
  - Before: only the field at the bottom was filled.
  - Expected: the new search runs; from other pages as before.

- [x] **The loading indicator shows for a search from the header (#2)**
  - Where: search box in the page header, on the search results page with results.
  - Before: the old results stayed until the new ones arrived, without the loading indicator.
  - Expected: the old results disappear, the indicator shows, then the new results.

- [ ] **The same query keeps its results (#2)**
  - Where: search box in the page header, on the search results page with results.
  - Before: the same query ran again and replaced the results.
  - Expected: the same query does nothing; a changed query shows the loading indicator, then the new results,
    also after a search from the field at the bottom.
