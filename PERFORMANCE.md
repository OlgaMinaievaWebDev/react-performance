# Performance Optimization Report

## Baseline Measurements

### Interaction A: Sort countries

- **Commit duration**: 1.7 s
- **Render duration**: 259.9 ms
- **Screenshot**: ![Sort countries](./performance-starter/screenshots/baseline/sort_countries.png)
- **Observations**:
  - Sorting updates `sortOrder` or `sortField` in `App`, which causes the app subtree to render.
  - `CountryList` recalculates filtering and sorting during render.
  - Sorting by population repeatedly creates year data maps while comparing countries.
  - Many `CountryCard` components render again after sorting.
  - Each rendered `CountryCard` also renders its nested `DataTable`.

### Interaction B: Search countries

- **Commit duration**: 1.7 s
- **Render duration**: 219.2 ms
- **Screenshot**: ![Search countries](./performance-starter/screenshots/baseline/search_countries.png)
- **Observations**:
  - Typing in the search input updates `searchQuery` in `App`.
  - `CountryList` recalculates filtering and sorting on each input change.
  - Matching `CountryCard` components render again.
  - Nested `DataTable` components render for the matching countries.

### Interaction C: Change year

- **Commit duration**: 1.8 s
- **Render duration**: 283.8 ms
- **Screenshot**: ![Change year](./performance-starter/screenshots/baseline/change_year.png)
- **Observations**:
  - Changing the year updates `selectedYear` in `App`, which causes the app subtree to render.
  - `CountryList` renders because `selectedYear` affects population sorting and card values.
  - Many `CountryCard` components render again.
  - Each card renders its nested `DataTable` for the selected year.

### Interaction D: Toggle column

- **Commit duration**: 0.9 s
- **Render duration**: 37.3 ms
- **Screenshot**: ![Toggle column](./performance-starter/screenshots/baseline/toggle_column.png)
- **Observations**:
  - Toggling a column updates `selectedColumns` in `App`.
  - `ColumnModal` renders because the selected checkbox state changes.
  - `CountryList` renders because `selectedColumns` is passed to each card.
  - Many `CountryCard` components render again.
  - Each `DataTable` renders with a different columns array.

## Optimized Measurements

### Interaction A: Sort countries

- **Commit duration**: 0.8 s
- **Render duration**: 61.2 ms
- **Screenshot**: ![Sort Countries](./performance-starter/screenshots/optimized/sort_countries.png)

### Interaction B: Search countries

- **Commit duration**: 1.4 s
- **Render duration**: 30.9 ms
- **Screenshot**: ![Search countries](./performance-starter/screenshots/optimized/search_countries.png)

### Interaction C: Change year

- **Commit duration**: 1.8 s
- **Render duration**: 71.2 ms
- **Screenshot**: ![Change year](./performance-starter/screenshots/optimized/change_year.png)

### Interaction D: Toggle column

- **Commit duration**: 0.7 s
- **Render duration**: 18.1 ms
- **Screenshot**: ![Toggle column](./performance-starter/screenshots/optimized/toggle_column.png)

## Optimization 1: Stable Keys

Changed country card keys from array indexes to stable country IDs.
This helps React preserve component identity when sorting or filtering.

## Optimization 2: Memoized Filtering and Sorting

Changed `CountryList` to memoize the filtered and sorted countries with `useMemo`. This prevents filtering and sorting from running again when unrelated state changes, such as toggling visible columns.

## Optimization 3: Memoized SearchBar

Memoized `SearchBar` with `React.memo` and stabilized `handleSearch` with `useCallback`. This prevents the search input from rendering when unrelated state changes, such as changing the selected year.

## Optimization 4: Memoized YearSelector

Memoized the available years list with `useMemo`, memoized `YearSelector` with `React.memo`, and stabilized `handleYearChange` with `useCallback`. This prevents the year selector from rendering when unrelated state changes.

## Optimization 5: Memoized CountryCard Calculations

Memoized `CountryCard` with `React.memo` and memoized the year data map with `useMemo`. This reduces repeated data transformations inside each country card and allows cards to skip rendering when their props do not change.

## Optimization 6: Memoized DataTable Year Lookup

Replaced filtering by year with a memoized lookup for the selected year record. This avoids creating a filtered array every time each data table renders.

## Optimization 7: Virtualized Country List

Replaced rendering all country cards with a virtualized list using `react-window`.
This renders only visible country cards instead of the entire filtered list, reducing DOM work for large datasets.

## Summary of Improvements

| Interaction      | Baseline (ms) | Optimized (ms) | Improvement |
| ---------------- | ------------- | -------------- | ----------- |
| Sort countries   | 259.9         | 61.2           | 76.45%      |
| Search countries | 219.2         | 30.9           | 85.90%      |
| Change year      | 283.8         | 71.2           | 74.91%      |
| Toggle column    | 37.3          | 18.1           | 51.47%      |
| **Average**      | **200.05**    | **45.35**      | **77.33%**  |
