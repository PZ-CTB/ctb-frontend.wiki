- api: 
  - Responsible for creating an instance of axios and methods with appropriate headers.

- assets: 
  - Contains various assets used in the project.

- auth: 
  - Handles all authentication-related functionalities such as login, logout, registration, authentication context, and authentication hooks.

- components:
  - form: Contains components related to forms.
  - ui: Contains components related to user interface, used in multiple places in the application.
  - layout: Contains application layouts for both protected and not protected routes.

- pages: 
  - Contains components for logged-in user pages (protected routes).

- router: 
  - Handles routing for the entire application.

- routes: 
  - Contains all the URLs used in the application.

- rquery: 
  - Provides React Query provider, client, and hooks to avoid code duplication when using React Query.

- snackbar: 
  - Provides the provider and hooks for Notistack Snackbar.

- stock: 
  - Handles everything related to "stock," including API queries and stock chart component.

- theme: 
  - Configures the theme for the application, provides the theme provider, and includes custom styles.

- user: 
  - Handles everything related to "user," including API queries and user context.

- utils: 
  - Contains utility functions and custom hooks for the application.

- wallet: 
  - Handles everything related to "wallet," including API queries.

- App.tsx: 
  - The main component of the entire application.

- providers.tsx: 
  - Usage of providers for the entire application.