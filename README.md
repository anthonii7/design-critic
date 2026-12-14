# Design Critic: Evaluate API URIs

## Part 1: URI Evaluations

| # | URI | REST? | Problem | Fixed version |
|---|---|---|---|---|
| 1 | `GET /getAllUsers` | ❌ | Verb in the URL ("getAll"). GET already means "get" | `GET /users` |
| 2 | `POST /users` | ✅ | Plural noun + POST to the collection = create a user | `POST /users` |
| 3 | `GET /user/5` | ❌ | Singular noun. Collections should always be plural | `GET /users/5` |
| 4 | `DELETE /removeProduct?id=12` | ❌ | Verb in the URL, and the id should be in the path, not a query param | `DELETE /products/12` |
| 5 | `GET /products?category=electronics&sort=price` | ✅ | Filtering and sorting with query parameters is correct | `GET /products?category=electronics&sort=price` |
| 6 | `PUT /updateUser/5` | ❌ | Verb in the URL. PUT already means "update" | `PUT /users/5` |
| 7 | `GET /users/5/orders` | ✅ | One level of nesting for "orders that belong to user 5" | `GET /users/5/orders` |
| 8 | `GET /users/5/orders/10/items/3/reviews/1/replies` | ❌ | Nested way too deep. Once you have an id you don't need the whole chain | `GET /reviews/1/replies` |

**Rules I used:**
- Plural nouns for resources, no verbs. The HTTP method is the action
- The id of one specific item goes in the path (`/products/12`)
- Filtering, sorting and searching go in query parameters (`?category=...`)
- Nest only one level deep. If it gets longer, give the resource its own top-level endpoint

## Part 2: Recipe Manager API

**Resources:** `recipes`, `ingredients`, `authors`

| Action | Method | URI | Success response |
|---|---|---|---|
| List all recipes | GET | `/recipes` | 200 + list of recipes |
| Get one recipe | GET | `/recipes/{id}` | 200 + the recipe (404 if not found) |
| Create a recipe | POST | `/recipes` | 201 + the new recipe |
| Update a recipe | PUT | `/recipes/{id}` | 200 + the updated recipe |
| Delete a recipe | DELETE | `/recipes/{id}` | 204 (no content) |
| Get all ingredients for a recipe | GET | `/recipes/{id}/ingredients` | 200 + list of ingredients |
| Filter recipes by cuisine | GET | `/recipes?cuisine=italian` | 200 + matching recipes |
| Get all recipes by an author | GET | `/authors/{id}/recipes` | 200 + that author's recipes |

**Example request body for creating a recipe (`POST /recipes`):**

```json
{
  "title": "Chicken Tacos",
  "cuisine": "mexican",
  "author_id": 3,
  "prep_minutes": 25,
  "ingredients": ["chicken", "tortillas", "onion", "cilantro", "lime"]
}
```

**Design choices:**
- Ingredients belong to a recipe, so `/recipes/{id}/ingredients` is one level of nesting, which is fine.
- For "recipes by an author" I used `/authors/{id}/recipes` because it reads naturally. `/recipes?author_id=3` would also work, and it's better if you want to combine filters, like `/recipes?author_id=3&cuisine=italian`.
- The same query parameters can stack: `/recipes?cuisine=italian&sort=prep_minutes`.
- `PATCH /recipes/{id}` could be added later for changing just one field (like the title) instead of sending the whole recipe.
