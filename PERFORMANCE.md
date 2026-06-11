# Performance Optimization Report

## Baseline Measurements

### Interaction A: Sort countries

- **Commit duration**: 1.7 s
- **Render duration**: 259.9 ms
- **Screenshot**: ![Sort countries](./performance-starter/screenshots/baseline/sort_countries.png)
- **Observation**: 
- Sorting updates `sortOrder` or `sortField` in `App`, which causes the app subtree to render.
- `CountryList` recalculates filtering and sorting during render.
- Sorting by population repeatedly creates year data maps while comparing countries.
- Many `CountryCard` components render again after sorting.
- Each rendered `CountryCard` also renders its nested `DataTable`.


### Interaction B: Search countries

- **Commit duration**: 1.7 s
- **Render duration**: 219.2 ms
- **Screenshot**: ![Search countries](./performance-starter/screenshots/baseline/search_countries.png)
- **Observation**: 

### Interaction C: Change year

- **Commit duration**: 1.8 s
- **Render duration**: 30.2 ms
- **Screenshot**: ![Change year](./performance-starter/screenshots/baseline/change_year.png)
- **Observation**: 
- Changing the year updates `selectedYear` in `App`, which causes the app subtree to render.
- `SearchBar` renders again even though the search value did not change.
- `CountryList` renders because `selectedYear` affects population sorting and card values.
- Many `CountryCard` components render again.
- Each card renders its nested `DataTable` for the selected year.

### Interaction D: Toggle column

- **Commit duration**: 0.9 s
- **Render duration**: 37.3 ms
- **Screenshot**: ![Toggle column](./performance-starter/screenshots/baseline/toggle_column.png)
- **Observation**: 


## Summary of Improvements

| Interaction      | Baseline (ms) | Optimized (ms) | Improvement |
| ---------------- | ------------- | -------------- | ----------- |
| Sort countries   | \_\_\_        | \_\_\_         | \_\_\_%     |
| Search countries | \_\_\_        | \_\_\_         | \_\_\_%     |
| Change year      | \_\_\_        | \_\_\_         | \_\_\_%     |
| Toggle column    | \_\_\_        | \_\_\_         | \_\_\_%     |
| **Average**      | **\_\_\_**    | **\_\_\_**     | **\_\_\_%** |