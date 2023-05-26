- **api**: Responsible for creating an instance of Axios and implementing methods with appropriate headers for handling API requests and communication.

- **assets**: Stores various assets such as images, fonts, and other resources used throughout the project for styling and content.

- **auth**: Handles authentication-related functionalities, including login, logout, registration, and manages the authentication context and hooks for user authentication.

- **components/form**: Contains reusable components related to forms, such as input fields, validation logic, and form submission handling.

- **components/ui**: Holds reusable components related to the user interface, including buttons, modals, notifications, and other UI elements used across the application.

- **components/layout**: Defines the layout components for both protected and non-protected routes in the application, including navigation, headers, footers, and other structural elements.

- **pages**: Contains components for specific pages of the application that are rendered for logged-in users, providing functionality and content specific to those pages.

- **router**: Handles the routing mechanism of the application, determining which components to render based on the current URL.

- **routes**: Contains a collection of all URLs used in the application, defining the mapping between URLs and the corresponding components.

- **rquery**: Provides a React Query provider, client, and hooks for managing API data fetching, caching, and state management in a centralized manner.

- **snackbar**: Provides a provider and hooks for managing and displaying notifications using the Notistack library.

- **stock**: Handles everything related to "stock," including API queries, data retrieval, and rendering stock-related components such as charts.

- **theme**: Manages the configuration of the application's theme, including the definition of colors, typography, and other styling options.

- **user**: Handles everything related to "user," including API queries, authentication status, and user-specific context and data management.

- **utils**: Contains utility functions and custom hooks used throughout the application for common tasks, such as data manipulation, date formatting, and other helper functions.

- **wallet**: Handles everything related to "wallet," including API queries, transaction management, and balance tracking.

- **App.tsx**: The main component of the entire application, responsible for rendering the appropriate components based on the current route and handling global application state.

- **providers.tsx**: Defines and configures the provider components used for managing global state, such as authentication, data fetching, and theme settings.
