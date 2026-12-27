# Hotel Booking API Testing Suite (Postman)

Automated end-to-end REST API testing suite built in Postman against the public [Restful-Booker](https://restful-booker.herokuapp.com/) API.

Covers full **CRUD operations**, **cookie-based auth chaining**, **environment variable management**, and **negative test cases** (**7 requests, 13 assertions**).

## Project Structure
- `collections/` — Postman Collection v2.1 (`Hotel Booking API Tests`)
- `environments/` — Environment variables (`baseUrl`, `token`, `bookingId`)

## Test Coverage (Run Order)
1. **POST Login** (`/auth`) — Authenticates and captures `token` (2 assertions)
2. **POST Create Booking** (`/booking`) — Creates a booking and captures `bookingId` (2 assertions)
3. **GET Get Booking by ID** (`/booking/{{bookingId}}`) — Validates persistence and `firstname` (2 assertions)
4. **PUT Update Booking** (`/booking/{{bookingId}}`) — Updates `totalprice` to `200` using cookie auth (2 assertions)
5. **DELETE Delete Booking** (`/booking/{{bookingId}}`) — Cleans up using cookie auth (1 assertion)
6. **GET Get Invalid Booking** (`/booking/99999999`) — Negative test expecting `404 Not Found` (2 assertions)
7. **DELETE Delete Without Auth** (`/booking/1`) — Negative auth test expecting `403 Forbidden` (2 assertions)

## How to Run
1. Import both JSON files into Postman.
2. Select **Restful Booker - Prod** in the environment dropdown.
3. Open **Hotel Booking API Tests** → **Run collection** (`Iterations: 1`).
4. Expected result: **13 passed, 0 failed**.
