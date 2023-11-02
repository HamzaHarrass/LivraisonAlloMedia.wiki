# Project Structure

Below is the directory structure of our project:

- `.config`
  - `DBConnection.js`: Configuration file for the database connection.
  - `nodeMailerConfig.js`: Configuration file for NodeMailer.

- `.controllers`
  - `authController.js`: Controller responsible for handling authentication-related logic.

- `.helpers`: Directory for helper functions and utilities.

- `.lib`: Directory for your custom libraries or modules.

- `.middleware`
  - `authMiddleware.js`: Middleware for authentication and authorization.

- `.models`
  - `Roles.js`: Model definition for user roles.
  - `Users.js`: Model definition for user data.

- `.node_modules`: Directory for installed Node.js modules (created by npm/yarn).

- `.routes`
  - `authRouter.js`: Router for authentication-related routes.

- `.views`: Directory for view templates (if your project is using server-side rendering).

- `.env`: Configuration file for environment variables.

- `app.js`: Main application entry point.

- `Dockerfile`: Configuration for Docker (if applicable).

- `forgot.test.js`: Test file for forgot password functionality.

- `login.test.js`: Test file for login functionality.

- `package-lock.json`: Auto-generated file describing the exact dependency tree.

- `package.json`: Configuration file for Node.js dependencies.

- `README.md`: Project's main documentation file.

- `register.test.js`: Test file for user registration functionality.

