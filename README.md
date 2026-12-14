# Design Critic: Evaluate API URIs

## Part 1: URI Evaluations

| # | URI | Follows REST? | Fix |
|---|---|---|---|
| 1 | `GET /getAllUsers` | No - has a verb in it, GET already means get | `GET /users` |
| 2 | `POST /users` | Yes | - |
| 3 | `GET /user/5` | No - should be plural | `GET /users/5` |
| 4 | `DELETE /removeProduct?id=12` | No - verb in the URL and the id should be in the path | `DELETE /products/12` |
| 5 | `GET /products?category=electronics&sort=price` | Yes - filtering and sorting go in query params | - |
| 6 | `PUT /updateUser/5` | No - verb in the URL, PUT already means update | `PUT /users/5` |
| 7 | `GET /users/5/orders` | Yes - one level of nesting is fine | - |
| 8 | `GET /users/5/orders/10/items/3/reviews/1/replies` | No - nested way too deep | `GET /reviews/1/replies` |

## Part 2: Recipe Manager API

| Action | Method + URI |
|---|---|
| List all recipes | `GET /recipes` |
| Get a specific recipe | `GET /recipes/{id}` |
| Create a new recipe | `POST /recipes` |
| Update a recipe | `PUT /recipes/{id}` |
| Delete a recipe | `DELETE /recipes/{id}` |
| Get all ingredients for a recipe | `GET /recipes/{id}/ingredients` |
| Filter recipes by cuisine | `GET /recipes?cuisine=italian` |
| Get all recipes by an author | `GET /authors/{id}/recipes` |
