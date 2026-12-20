# EventHub – Django REST API

A RESTful backend application built using **Python, Django, and Django REST Framework** for managing events and seat reservations.

EventHub allows users to create and browse events, reserve seats, cancel reservations, and track available seats. It also includes request logging middleware to monitor API requests.

## 1. Technologies Used

- Python
- Django
- Django REST Framework
- SQLite
- Django ORM
<!-- - Postman -->
- Git and GitHub

## 2. Features

- Create, update, delete, and list events.
- View event details.
- Filter events by status.
- Filter events by venue.
- Create seat reservations.
- Automatically deduct available seats after reservation.
- Prevent overbooking.
- Cancel reservations.
- Automatically restore seats after cancellation.
- Filter reservations by event ID.
- Request logging middleware.
- Database transaction handling for reservation operations.

## 3. Project Structure

```text
eventhub/
│
├── manage.py
├── requirements.txt
├── README.md
├── db.sqlite3
│
├── eventhub/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── events/
    ├── migrations/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── serializers.py
    ├── views.py
    ├── urls.py
    └── middleware.py
```

## 4. Installation and Setup

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd eventhub
```

### Step 2: Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

If requirements.txt is not available:

```bash
pip install django djangorestframework
```

### Step 4: Run database migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 5: Start the development server

```bash
python manage.py runserver
```

Application URL:

```text
http://127.0.0.1:8000/
```

API base URL:

```text
http://127.0.0.1:8000/api/
```

## 5. API Endpoints

### Event APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/events/` | List all events |
| POST | `/api/events/` | Create an event |
| GET | `/api/events/{id}/` | Retrieve event details |
| PUT | `/api/events/{id}/` | Update an event |
| PATCH | `/api/events/{id}/` | Partially update an event |
| DELETE | `/api/events/{id}/` | Delete an event |

### Event Filtering

Filter events by status:

```http
GET /api/events/?status=upcoming
```

Filter events by venue:

```http
GET /api/events/?venue=Jaipur
```

### Reservation APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reservations/` | List all reservations |
| POST | `/api/reservations/` | Create a reservation |
| GET | `/api/reservations/{id}/` | Retrieve reservation details |
| POST | `/api/reservations/{id}/cancel/` | Cancel a reservation |

Filter reservations by event:

```http
GET /api/reservations/?event_id=1
```

## 6. Sample API Requests

### Create Event

**POST** `/api/events/`

Request Body:

```json
{
    "title": "Django Developer Conference",
    "venue": "Jaipur",
    "date": "2027-09-20",
    "total_seats": 500,
    "available_seats": 500,
    "status": "upcoming"
}
```

Expected response: `201 Created`

### Create Reservation

**POST** `/api/reservations/`

Request Body:

```json
{
    "event": 1,
    "attendee_name": "Priya Sharma",
    "attendee_email": "priya@example.com",
    "seats_reserved": 2
}
```

Expected response: `201 Created`

The available seats will automatically decrease by 2.

### Overbooking Validation

If the requested seats exceed available seats, the API returns:

**400 Bad Request**

Example:

```json
{
    "non_field_errors": [
        "Only 1 seat(s) available."
    ]
}
```

### Cancel Reservation

**POST** `/api/reservations/1/cancel/`

No request body is required.

Expected response: `200 OK`

The reservation status changes to `cancelled`, and the reserved seats are restored to the event.

## 7. Middleware – Request Logging

Custom `RequestLoggingMiddleware` is implemented in:

```text
events/middleware.py
```

It logs:

- HTTP request method.
- Request path.
- Response status code.
- Request processing duration.

Example terminal output:

```text
Request Started: GET /api/events/
GET /api/events/ - 200 - 0.03s
```

Middleware is registered in the Django `MIDDLEWARE` settings.

## 8. Database Models

### Event

Stores event information:

- Title
- Venue
- Date
- Total seats
- Available seats
- Status
- Created timestamp

### Reservation

Stores reservation information:

- Event (ForeignKey)
- Attendee name
- Attendee email
- Seats reserved
- Reservation status
- Created timestamp

Relationship: One Event can have multiple Reservations.

## 9. Testing

APIs can be tested using Postman.

Testing checklist:

- [ ] Create an event.
- [ ] List all events.
- [ ] Filter events by status.
- [ ] Filter events by venue.
- [ ] Create a reservation.
- [ ] Verify available seats decrease.
- [ ] Test overbooking validation.
- [ ] Cancel a reservation.
- [ ] Verify available seats are restored.
- [ ] Filter reservations by event ID.
- [ ] Verify middleware logs in the terminal.


## 10. API Testing Screenshots

### 1. Successful Reservation (201 Created)
![Successful Reservation](screenshots/create-reservation.png)

### 2. Overbooking Validation (400 Bad Request)
![Overbooking Error](screenshots/overbooking-error.png)

### 3. Successful Cancellation (200 OK)
![Cancel Reservation](screenshots/cancel-reservation.png)

### 4. Events Listing (200 OK)
![Events List](screenshots/events-list.png)

### 5. Middleware Request Logs
![Middleware Logs](screenshots/middleware-logs.png)


## 11. Future Improvements

- JWT authentication.
- User-specific reservations.
- Pagination and search.
- API permissions.
- Automated unit and integration tests.
- PostgreSQL database support.

## 12. Author

**Rahul Kumar Sahu**

GitHub: YOUR_GITHUB_PROFILE_URL

---

**Project:** EventHub – Django REST API  
**Status:** Development / Assignment Project