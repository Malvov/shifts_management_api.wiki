Version 1 endpoints for shifts_management_api

Return format: JSON:API and camelCase keys

# Endpoints

## Employees

### GET /api/v1/employees
Returns employees list. User must be authenticated.

### GET /api/v1/employees/:id
Returns employee with :id. Available for admin or current user.

## Users

### GET /api/v1/user_token
Returns JWT token from [Knock](https://github.com/nsarno/knock) for authentication. Available when _loggin in_.

### GET /api/v1/users
Returns list of all users. User must be authenticated.

### POST /api/v1/users
Creates new user with nested employee. Only for admin role.

### GET /api/v1/users/:id
Returns user with :id. If :id is not a number (i.e. 'login'), will return current_user info.

### PATCH  /api/v1/users/:id
Updates :id user with nested employee. Only for admin role.

### PUT /api/v1/users/:id
Updates :id user with nested employee. Only for admin role.

### DELETE /api/v1/users/:id
Deletes user with :id. Only for admin role.

## Shifts

### GET /api/v1/shifts
If current user is admin, it will return a list of all shifts. Else it will return list of logged in employee shifts. Only for admin role.

### POST /api/v1/shifts
Creates new shift. Only for admin role.

### GET /api/v1/shifts/:id
Returns shift with :id. User must be authenticated.

### PATCH  /api/v1/shifts/:id.
Updates shift with :id. Only for admin role.

### PUT  /api/v1/shifts/:id.
Updates shift with :id.Only for admin role.

### DELETE /api/v1/shifts/:id
Deletes shift with :id. Only for admin role.

