# Project Brief: Workforce360 (Serene Productivity)

## Overview
Workforce360 is a mobile-first employee productivity and wellness portal designed to streamline administrative tasks like attendance, work logging, leave management, and meal planning. The design philosophy, "Serene Productivity," prioritizes a calm, focused, and low-friction user experience using a soft blue color palette, generous whitespace, and intuitive interactive patterns.

## Core Features & Workflows

### 1. Home & Task Management
- **Dashboard**: A personalized greeting with a progress-based checklist of pending actions.
- **Task Distinction**: Visual color-coding for different domains:
    - **Attendance**: Yellow/Gold accents.
    - **Work Log**: Purple/Lavender accents.
    - **Brag Document**: Teal/Green accents.
- **Attendance Resolution**: A quick-action bottom drawer triggered by "Missing Attendance" alerts, allowing users to apply for manual attendance or leave without leaving the context of the home screen.

### 2. Work Log System
- **Frictionless Entry**: Quick-select buttons for common durations (8 hrs, 9 hrs, 7 hrs) and a custom input field.
- **Date Management**: Rapid toggles for "Today" and "Yesterday" with a compact calendar picker for historical entries.
- **Project Search**: Real-time project and task searching with auto-complete suggestions to minimize typing.

### 3. Food Planner
- **Hybrid Navigation**: Users can toggle between a high-density Monthly Grid view for long-term scanning and a detailed Weekly View for day-to-day planning.
- **Defaulting Engine**: A "Set Defaults" section allows users to define standard meal preferences (e.g., Regular vs. Diet Lunch) that auto-populate the calendar.
- **Meal Logic**: 
    - **Lunch**: Regular, Diet, or Fasting.
    - **Evening Snack**: Regular, Fruits, or Fasting.
- **Visual Status**: Daily status is indicated by color-coded bars on the calendar grid.

### 4. Leave & Attendance
- **Leave Application**: Structured form for selecting leave types (General, Annual, Unpaid, Other), date ranges with native-feeling pickers, and reason descriptions.
- **Manual Attendance**: A specialized flow for correcting missing entries, including date selection, entry/exit time pickers, and reason tagging (WFH vs. Entry Missing).

### 5. Brag Document Wizard
- **Step-by-Step Experience**: A multi-step wizard (Progress Tracking, Core Metrics, Qualitative Wins, Submission) to manage complex data entry without cognitive overload.
- **Performance Metrics**: Integrated tracking for SBU Head approval, actual vs. expected attendance, and PM clock percentages.

### 6. User Profile & Settings
- **Tabbed Interface**: Organized into **Security**, **Appearance**, and **Notifications**.
- **Personalization**:
    - **Appearance**: Mode selection (Light, Dark, System) and color scheme preferences.
    - **Notifications**: Granular toggles for Brag Document, Work Log, and Attendance reminders.
- **Security**: Direct access to password management and account-level safety features.

## Design System: Serene Productivity v2
- **Primary Color**: `#0099dd` (Active Blue)
- **Typography**: Plus Jakarta Sans (Modern, highly readable)
- **Shape Language**: Rounded (8px - 16px) for a soft, approachable feel.
- **Elevation**: Subtle shadows (`shadow-sm`) and backdrop blurs for depth without clutter.

## Technical Specifications
- **Target Device**: Mobile (Responsive design principles)
- **UI Architecture**: Component-based (TopAppBar, BottomNavBar, BottomDrawers)
- **Branding**: "Workforce360" (Transitioned from "Serene")
