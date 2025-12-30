# Repository Pull Requests

This document tracks the current state of pull requests in the repository.

## Open Pull Requests

### #43 - Fix: Safari localStorage persistence issue
**Author:** @contributor-1  
**Base:** `main`  
**Labels:** `bug`  
**Status:** Open  
**Created:** 2024-01-16

Fixes issue #42. Added Safari-specific handling for localStorage operations.

**Changes:**
- Added try-catch around localStorage operations
- Added fallback for Safari private browsing mode
- Updated error handling

---

### #44 - Add inline editing for todos
**Author:** @feature-dev  
**Base:** `main`  
**Labels:** `enhancement`, `ui/ux`  
**Status:** Open (Draft)  
**Created:** 2024-01-15

Implements feature request #41. Allows users to click on todo text to edit inline.

**Changes:**
- Added edit mode to TodoItem component
- Double-click to edit, Enter to save, Escape to cancel
- Visual feedback during editing

**TODO:**
- [ ] Add tests
- [ ] Update documentation

---

## Merged Pull Requests

### #28 - Fix: Make delete button visible on mobile
**Author:** @mobile-fix-dev  
**Merged:** 2024-01-02  
**Labels:** `bug`, `ui/ux`  
**Closes:** #30

Changed delete button to always be visible on mobile devices instead of only on hover.

---

### #27 - Add todo counter in footer
**Author:** @new-contributor  
**Merged:** 2023-12-30  
**Labels:** `enhancement`  
**Closes:** #29

Added a counter showing number of active todos in the footer.

---

### #26 - Refactor: Improve component structure
**Author:** @refactor-dev  
**Merged:** 2023-12-25  
**Labels:** `refactor`  
**Status:** Merged

Reorganized components for better maintainability. No functional changes.

---

### #25 - Fix: Prevent adding empty todos
**Author:** @bug-fixer  
**Merged:** 2023-12-22  
**Labels:** `bug`  
**Closes:** #28

Added validation to prevent submitting empty todo items.

---

### #24 - Add localStorage persistence
**Author:** @feature-implementer  
**Merged:** 2023-12-10  
**Labels:** `enhancement`  
**Closes:** #26

Implemented localStorage to persist todos across page refreshes.

---

### #23 - Update README with better instructions
**Author:** @doc-updater  
**Merged:** 2023-12-05  
**Labels:** `documentation`

Improved README with clearer setup instructions and added prerequisites section.

---

### #22 - Fix: CSS color scheme issues
**Author:** @css-fixer  
**Merged:** 2023-11-28  
**Labels:** `bug`, `ui/ux`

Fixed color contrast issues in light mode and improved dark mode support.

---

## Closed (Not Merged) Pull Requests

### #21 - Add todo priorities
**Author:** @feature-proposer  
**Closed:** 2023-11-20  
**Labels:** `enhancement`  
**Status:** Closed (not merged)

Proposed adding priority levels to todos. Closed after discussion - decided to keep app simple for now. May revisit in future.

---

### #20 - Migrate to Next.js
**Author:** @framework-advocate  
**Closed:** 2023-11-15  
**Labels:** `refactor`  
**Status:** Closed (not merged)

Proposed migrating from Vite to Next.js. Closed - team decided to stick with current stack.

