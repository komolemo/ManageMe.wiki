ph-1-0-008-app-header-functional-design-eng

# [ph-1-0] App Header Functional Design

# ■ Overview
This document defines the functional design of the common application header implemented in `src/components/layout/AppHeader.tsx`.

The header is displayed at the top of the application and provides access to the application name, Document/task search entry point, unread notifications, and settings navigation.

# ■ Purpose
The purpose of the header is to keep common navigation and utility actions available from every major screen without interrupting the current page content.

# ■ Target Component
* `src/components/layout/AppHeader.tsx`

# ■ Related Components and Data
## Components
* `AppHeader`
* `HeaderSearchForm`
* `SearchSuggestions`
* `NotificationBell`
* `UnreadNotificationBadge`
* `NotificationDialogContent`
* `SettingsButton`

## UI Primitives
* `Button`
* `Input`
* `Badge`
* `Dialog`
* `DialogContent`
* `DialogHeader`
* `DialogTitle`
* `DialogTrigger`

## Data
* `searchSuggestions`
* `sampleUnreadNotifications`

# ■ Layout
## Header
* The header is fixed to the top of the viewport with `sticky top-0`.
* Header height is `48px`.
* The header contains three areas:
  1. Left: application name `ManageMe`
  2. Center: search form
  3. Right: notification button and settings button

## Search Form
* The search form is placed in the center area.
* The form width is flexible and capped at `400px`.
* The form contains:
  * Search input
  * Clear button
  * Search submit button
  * Search suggestion list

## Notification Dialog
* The notification dialog is displayed below the bell button.
* The dialog is positioned from the top-right side of the viewport instead of the default centered modal placement.
* The default close `X` button is hidden.
* The unread notification list is scrollable.

# ■ Behavior
## Application Name
* Displays `ManageMe`.
* The text is truncated if the available width is insufficient.

## Search Input
* The user can enter a search keyword.
* Leading and trailing whitespace is ignored when determining whether the query is empty.
* The clear button appears only when the input has a value.
* Pressing the clear button resets the input value.
* The search submit button is disabled when the trimmed query is empty.
* Search result page navigation is out of scope for this component.

## Search Suggestions
* Suggestions are displayed when:
  * The search input is focused.
  * The trimmed query is not empty.
* Suggestions are filtered from `searchSuggestions`.
* The filter checks:
  * suggestion kind
  * title
  * scope
  * excerpt
  * keywords
* The displayed suggestions are limited to five items.
* Selecting a suggestion sets the search input value to the suggestion title and hides the suggestion list.
* If no suggestion matches, `No suggestions found` is displayed.

## Notification Bell
* The bell button displays the unread notification count when unread sample notifications exist.
* The unread count is shown as a red badge at the upper-right of the bell button.
* Pressing the bell button opens or closes the notification dialog.

## Notification List
* The dialog displays unread sample notifications.
* Each notification displays:
  * title
  * time
  * body
* The list scrolls when the notification area exceeds the maximum height.
* Scrollbar styling is defined by `notification-scrollbar` in `src/globals.css`.
* The scrollbar is thin.
* The scrollbar colors change between light mode and dark mode.

## Settings Button
* Pressing the settings button calls `onNavigate("settings")`.
* The parent component is responsible for applying the actual page transition.

# ■ State
## Search State
* `searchQuery`: stores the search input text.
* `isSearchFocused`: controls whether the suggestion list can be displayed.

## Derived Values
* `trimmedSearchQuery`: search query after trimming whitespace.
* `visibleSuggestions`: filtered suggestion list.
* `showsSuggestions`: true when the input is focused and the trimmed query is not empty.
* `unreadNotificationCount`: number of unread notifications.

# ■ Styling Requirements
* The header must preserve contrast in both light and dark themes.
* Header controls use transparent backgrounds and hover states that match the active theme.
* The notification dialog uses dark-mode background styling when the app is in dark mode.
* The notification list scrollbar must remain visually lightweight and theme-aware.

# ■ Accessibility
* Search input and buttons have accessible labels.
* The suggestion list uses `role="listbox"`.
* Suggestion items use `role="option"`.
* The unread badge is marked `aria-hidden` because the unread count is included in the bell button label.

# ■ Current Limitations
* Notification data is sample data and is not connected to an API.
* Search submission does not navigate to a search result page.
* Search suggestions are local sample data only.

# ■ Acceptance Criteria
* The header is displayed at the top of major screens.
* The application name is visible.
* Search input, search button, notification button, and settings button are visible.
* Search suggestions are displayed from sample data while typing.
* The notification bell displays an unread count badge when unread notifications exist.
* Pressing the notification bell opens and closes the unread notification dialog.
* The notification dialog appears below the bell button.
* The notification dialog does not display the default close `X` button.
* The notification list scrollbar is thin and changes color between light and dark modes.
* Pressing the settings button navigates to the settings page.
