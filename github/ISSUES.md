# Repository Issues

This document tracks the current state of issues in the repository.

## Open Issues

### #42 - [BUG] Todos not persisting after page refresh in Safari
**Labels:** `bug`, `help wanted`  
**Created:** 2024-01-15  
**Author:** @safari-user  
**Status:** Open

Todos are not being saved to localStorage in Safari. Works fine in Chrome and Firefox.

---

### #41 - [FEATURE] Add ability to edit todos inline
**Labels:** `enhancement`, `ui/ux`  
**Created:** 2024-01-14  
**Author:** @feature-requester  
**Status:** Open

It would be great if users could click on a todo item to edit it directly, rather than having to delete and recreate it.

---

### #40 - [FEATURE] Add due dates to todos
**Labels:** `enhancement`  
**Created:** 2024-01-12  
**Author:** @productivity-user  
**Status:** Open

Allow users to set due dates for todos and show them in the list. Maybe add sorting by due date.

---

### #39 - [FEATURE] Dark mode toggle
**Labels:** `enhancement`, `ui/ux`  
**Created:** 2024-01-10  
**Author:** @dark-mode-fan  
**Status:** Open

Currently the app only respects system preferences. Add a manual toggle to switch between light and dark mode.

---

### #38 - [BUG] Clear completed button doesn't work when all todos are completed
**Labels:** `bug`  
**Created:** 2024-01-08  
**Author:** @bug-reporter  
**Status:** Open

When all todos are marked as completed, clicking "Clear completed" doesn't do anything. Should clear all items.

---

### #37 - [QUESTION] How to add custom styling?
**Labels:** `question`, `documentation`  
**Created:** 2024-01-05  
**Author:** @new-contributor  
**Status:** Open

I want to customize the colors and styling. Where should I look in the codebase?

---

### #36 - [FEATURE] Add keyboard shortcuts
**Labels:** `enhancement`, `ui/ux`  
**Created:** 2024-01-03  
**Author:** @power-user  
**Status:** Open

Add keyboard shortcuts like Enter to add, Escape to cancel, etc.

---

### #35 - [BUG] Long todo text overflows container
**Labels:** `bug`, `ui/ux`  
**Created:** 2024-01-01  
**Author:** @ui-tester  
**Status:** Open

When a todo item has very long text, it overflows the container instead of wrapping properly.

---

### #34 - [ENHANCEMENT] Improve mobile responsiveness
**Labels:** `enhancement`, `ui/ux`, `help wanted`  
**Created:** 2023-12-28  
**Author:** @mobile-user  
**Status:** Open

The app works on mobile but could be more touch-friendly. Larger tap targets, better spacing, etc.

---

### #33 - [FEATURE] Add todo categories/tags
**Labels:** `enhancement`  
**Created:** 2023-12-25  
**Author:** @organizer  
**Status:** Open

Allow users to organize todos with categories or tags, and filter by them.

---

### #32 - [PERFORMANCE] Optimize localStorage writes
**Labels:** `performance`, `refactor`  
**Created:** 2023-12-20  
**Author:** @performance-dev  
**Status:** Open

Currently we write to localStorage on every change. Should debounce or batch writes for better performance.

---

### #31 - [DOCUMENTATION] Add more examples to README
**Labels:** `documentation`, `good first issue`  
**Created:** 2023-12-18  
**Author:** @doc-maintainer  
**Status:** Open

README could use more examples and screenshots to help new users get started.

---

## Closed Issues

### #30 - [BUG] Delete button not visible on mobile
**Labels:** `bug`, `ui/ux`  
**Status:** Closed (2024-01-02)  
**Fixed in:** PR #28

---

### #29 - [FEATURE] Add todo counter
**Labels:** `enhancement`  
**Status:** Closed (2023-12-30)  
**Fixed in:** PR #27

---

### #28 - [BUG] Empty todo can be added
**Labels:** `bug`  
**Status:** Closed (2023-12-22)  
**Fixed in:** PR #25

---

### #27 - [QUESTION] What's the roadmap?
**Labels:** `question`  
**Status:** Closed (2023-12-15)  
**Resolution:** Answered in comments

---

### #26 - [FEATURE] Persist todos in localStorage
**Labels:** `enhancement`  
**Status:** Closed (2023-12-10)  
**Fixed in:** PR #24

