# React Todo App Assessment

## Objective

Complete the Todo application by implementing CRUD operations using the provided MockAPI endpoint.

### API Base URL

```txt
https://6a1fc015e96c1d13b5863e4d.mockapi.io/todo
```

## Requirements

### 1. Display Todos

- Fetch todos when the application loads.
- Render the todo list.

### 2. Add Todo

When a user enters a task and clicks **Add**:

- Send a POST request to the API.
- Add the newly created todo to the UI.

### 3. Toggle Todo Status

When a user marks a todo as complete/incomplete:

- Send a PUT request to the API.
- Update the UI accordingly.

### 4. Delete Todo

When a user clicks Delete:

- Send a DELETE request to the API.
- Remove the todo from the UI.

## Bonus (Optional)

- Search todos.
- Filter by All / Active / Completed.
- Create a custom hook (`useTodos`).

## Evaluation Criteria

- Correctness of CRUD operations.
- React fundamentals.
- State management.
- API integration.
- Code readability and organization.
- Error handling.
