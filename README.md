# Frontend Engineer Assignment

## Problem Statement

Build a **Campaign Analytics Dashboard** that displays advertising campaign data in a high-performance, interactive interface.

Media buyers need to monitor hundreds of campaigns daily. They need to quickly sort, filter, and analyze large datasets to make optimization decisions.

---

## Requirements

### Core Features

1. **Data Table**
   - Fetch and display data from a public API (see Data Sources below)
   - Must handle **5,000+ rows** without performance degradation
   - Minimum 6 columns of mixed data types

2. **Sorting**
   - Click column headers to sort (ascending/descending)
   - Visual indicator for current sort state

3. **Filtering**
   - Global search across text fields
   - At least one column-specific filter (dropdown or range)

4. **Column Management**
   - Resizable columns (drag to resize)
   - Show/hide columns

5. **Responsive Design**
   - Desktop (1200px+) and tablet (768px+)

### Performance Requirements

- Initial load < 2 seconds
- Smooth scrolling at 60fps with 5,000+ rows
- No UI freeze during sort/filter operations

---

## Tech Stack

| Requirement | Specification |
|-------------|---------------|
| Framework | Next.js 14+ (App Router) |
| Language | TypeScript (strict mode) |
| Styling | TailwindCSS |

---

## Data Sources

Use ONE of these public APIs. You must fetch real data — no hardcoded JSON files.

### Option 1: DummyJSON Products (Recommended)
```
GET https://dummyjson.com/products?limit=100&skip=0
```
- 194 products available
- Supports pagination, search, filtering
- Docs: https://dummyjson.com/docs/products

To get 5,000+ rows: Fetch all products and generate additional synthetic data based on the schema.

### Option 2: JSONPlaceholder
```
GET https://jsonplaceholder.typicode.com/posts
GET https://jsonplaceholder.typicode.com/comments
GET https://jsonplaceholder.typicode.com/users
```
- Combine multiple endpoints
- Docs: https://jsonplaceholder.typicode.com/

### Option 3: RandomUser API
```
GET https://randomuser.me/api/?results=5000
```
- Can request up to 5,000 users
- Rich user data with multiple fields
- Docs: https://randomuser.me/documentation

### Option 4: OpenLibrary
```
GET https://openlibrary.org/subjects/science.json?limit=1000
```
- Thousands of books available
- Docs: https://openlibrary.org/developers/api

---

## Evaluation Criteria

| Criteria | Weight | What We Look For |
|----------|--------|------------------|
| Code Organization | 25% | Folder structure, separation of concerns, naming conventions |
| Component Design | 20% | Reusability, props design, state management |
| Performance | 20% | Virtualization, efficient re-renders, large data handling |
| TypeScript | 15% | Strict mode, no `any`, proper typing |
| UI/UX | 10% | Consistent styling, interaction states, polish |
| Documentation | 10% | README quality, design decisions explained |

---

## Submission Checklist

Your submission must include:

- [ ] Working application that builds and runs
- [ ] Data fetched from a real public API
- [ ] All core features implemented
- [ ] README with:
  - [ ] Setup instructions
  - [ ] Design decisions and rationale
  - [ ] Tradeoffs you made
  - [ ] What you would improve with more time
  - [ ] Performance considerations
- [ ] (Bonus) Live demo URL

---

## What We're Looking For

**Problem Decomposition**
- How do you break this into components?
- What abstractions do you create?

**Performance Thinking**
- Do you consider virtualization upfront?
- How do you handle re-renders?

**Type Safety**
- Are your types precise and useful?
- Do you leverage TypeScript's features?

**Code Clarity**
- Can someone else understand your code?
- Is it maintainable?

---

## What to Avoid

- Using full-featured table libraries (AG Grid, TanStack Table, DataTables) — build the core yourself
- Ignoring TypeScript errors or using `any`
- No documentation
- Hardcoded/mocked data instead of API calls
- Over-engineering beyond requirements

---

## Bonus Points

- Keyboard navigation (arrow keys, enter to select)
- Export to CSV
- Dark mode toggle
- Unit tests
- URL state persistence (filters/sort in URL)
- Accessibility (ARIA labels, screen reader support)
- Pagination or infinite scroll

---

## Time Expectation

This assignment is designed to take **2-3 hours**. 

Focus on quality over quantity. A well-executed core solution beats a rushed feature-complete one.

---

Good luck! We're excited to see your approach.
