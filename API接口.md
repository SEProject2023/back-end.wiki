# User APIs

## User Registration

- **URL**: /api/v1/users/register/
- **Method**: POST
- **Request Body**: 

  ```json
  {
      "username": "your_username",
      "password": "your_password",
      "email": "your_email@example.com"
  }
  ```

- **Response**: 

  ```json
  {
      "id": 1,
      "username": "your_username",
      "email": "your_email@example.com",
      "register_date": "2023-06-08"
  }
  ```

## User Login

- **URL**: /api/v1/users/login/
- **Method**: POST
- **Request Body**:

  ```json
  {
      "username": "your_username",
      "password": "your_password"
  }
  ```

- **Response**:

  ```json
  {
      "token": "authentication_token"
  }
  ```

## Get User Information

- **URL**: /api/v1/users/{userId}/
- **Method**: GET
- **Response**:

  ```json
  {
      "id": 1,
      "username": "your_username",
      "email": "your_email@example.com",
      "register_date": "2023-06-08"
  }
  ```

## Modify User Information

- **URL**: /api/v1/users/{userId}/
- **Method**: PUT
- **Request Body**:

  ```json
  {
      "username": "new_username",
      "email": "new_email@example.com"
  }
  ```

- **Response**:

  ```json
  {
      "id": 1,
      "username": "new_username",
      "email": "new_email@example.com",
      "register_date": "2023-06-08"
  }
  ```

## User Logout

- **URL**: /api/v1/users/{userId}/
- **Method**: DELETE
- **Response**:

  ```json
  {
      "message": "User account has been deleted."
  }
  ```