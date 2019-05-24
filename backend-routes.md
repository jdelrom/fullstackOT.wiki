- Users
  * GET /api/users/:id (returns user info)
  * POST /api/users (sign up)
- Session
  * POST /api/session (login)
  * DELETE /api/session (logout)
- Restaurants
  * GET /api/restaurants (All Restaurants)
  * GET /api/restaurants/:id (Specific Restaurant)
  * POST /api/restaurants/ (Create Restaurant)
  * PATCH /api/restaurants/:id (Edit Restaurant)
- Reservations
  * GET /api/users/:id/reservations
  * POST /api/restaurants/:id/reservations
  * PATCH /api/reservations/:id
  * DELETE /api/reservations/:id
- Reviews
  * GET /api/restaurants/:id/reviews
  * POST /api/restaurants/:id/reviews
  * PATCH /api/reviews/:id
  * DELETE /api/reviews/:id
- Favorites
  * GET /api/users/:id/favorites
  * POST /api/favorites
  * DELETE /api/favorites/:id