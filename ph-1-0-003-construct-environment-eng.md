ph-1-0-003-construct-environment-eng

# [ph-1-0] Construct Environment

# ■ Overview
Construct the initial development environment for ManageMe.

The target framework and libraries are as follows.

## framework
* Tauri
* React

## libraries
### design
* shadcn/UI
* Radix UI
* Tailwind CSS

### State Management
* Zustand

# ■ Purpose
Prepare the frontend foundation for UI components, styling, and state management so ManageMe can be implemented as a Tauri desktop application.

# ■ Branch Name
`feature/construct-environment`

# ■ npm Commands
```ps
npm install zustand
npm install @radix-ui/react-slot class-variance-authority clsx tailwind-merge lucide-react
npm install -D tailwindcss @tailwindcss/vite
npx shadcn@latest init
```

# ■ Child Issues
- [ ] Install Tailwind CSS and configure global styles
- [ ] Initialize shadcn/UI
- [ ] Make Radix UI available for component implementation
- [ ] Install Zustand and create the initial state store structure
- [ ] Verify the development startup flow for Tauri and the frontend

# ■ Acceptance Criteria
* The application can start in development mode
* Tailwind CSS styles can be applied
* shadcn/UI and Radix UI components can be added
* A Zustand store can be referenced from the application
