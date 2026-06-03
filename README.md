# Cinema Booking API

## Setup

```bash
npm install
npm start
```

## Endpoints

### Get Movies
```
GET /movies
```

### Get Available Seats
```
GET /movies/:id/seats
```

### Create Booking
```
POST /bookings
Content-Type: application/json

{
  "movieId": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "seats": [
    {"row": "A", "number": 1},
    {"row": "A", "number": 2}
  ]
}
```

### Get Booking
```
GET /bookings/:id
```

### Get Bookings by Email
```
GET /bookings?email=john@example.com
```

### Cancel Booking
```
DELETE /bookings/:id
```
# MovieTicketBook
