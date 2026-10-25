# TicketHub — Ticketing System Design

## 1. Requirements

### Functional requirements

TicketHub must allow users to:
- Register, log in, and manage their accounts.
- Browse concerts and events and view event details.
- View available seats and their prices.
- Temporarily hold a seat while completing checkout.
- Pay for tickets securely.
- View their orders and purchased tickets.
- Receive confirmation after a successful purchase.

### Non-functional requirements

- **Speed:** Event pages should load quickly, and seat availability should update promptly, even during a big sale.
- **Correctness:** A seat must never be sold to two different customers.
- **Fairness:** The system should process requests fairly and prevent users from bypassing the queue or holding seats indefinitely.
- **Availability:** The website should remain usable during traffic spikes and recover from failures.
- **Security:** User information and payment details must be protected.
- **Scalability:** The system must handle millions of registered users and sudden increases in traffic.

## 2. Traffic Estimates

### Normal traffic

Given:
- Registered users: 2,000,000
- Daily visitors: 50,000
- Pages viewed per visitor: 10
- Tickets sold per day: 5,000

Daily page views:

50,000 × 10 = 500,000 page views per day.

Average page views per second:

500,000 ÷ 86,400 ≈ 5.8 page views per second.

This is an average. Actual traffic may be higher during busy periods.

### Big-sale traffic

For a popular concert:
- 200,000 people try to buy tickets in 10 minutes.
- Only 20,000 seats are available.

Average incoming buyer requests:

200,000 ÷ 600 ≈ 333 people per second.

The demand is ten times the number of available seats. Only one in ten people could receive a seat if every person wanted one seat.

The system should handle at least this estimated traffic, with extra capacity for sudden spikes. A virtual waiting room and request limits can protect the booking system.

These estimates describe people attempting to buy tickets, not the total number of HTTP requests. Browsing, refreshing, polling, and checkout can create additional requests.

## 3. API Design

The API allows the website to communicate with the backend.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/events` | Browse and search events |
| GET | `/api/events/:eventId` | View event details |
| GET | `/api/events/:eventId/seats` | View seat availability and prices |
| POST | `/api/seat-holds` | Temporarily hold a seat |
| DELETE | `/api/seat-holds/:holdId` | Release a held seat |
| POST | `/api/orders` | Create an order for held seats |
| POST | `/api/orders/:orderId/payment` | Start or confirm payment processing |
| GET | `/api/orders/:orderId` | View order status |
| GET | `/api/me/tickets` | View the logged-in user's tickets |

Protected endpoints require authentication. Seat-hold and order requests must validate ownership and availability. Payment requests should use idempotency keys so that retries do not create duplicate charges or orders.

A seat hold expires after a short period, such as five minutes. The server must enforce the expiration time.

## 4. Data Model

The database uses relational tables to maintain accurate booking records.

### Users

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `name` | User's name |
| `email` | Unique email address |
| `password_hash` | Securely stored password hash |
| `created_at` | Registration time |

### Events

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `name` | Event name |
| `venue` | Event location |
| `starts_at` | Event start time |
| `status` | Event sale status |

### Seats

Each seat belongs to an event.

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `event_id` | Foreign key to Events |
| `seat_number` | Seat label |
| `price` | Ticket price |
| `status` | Available, held, or sold |
| `hold_expires_at` | Hold expiration time, if held |
| `held_by_user_id` | User who holds the seat, if any |

A unique constraint on `(event_id, seat_number)` prevents duplicate seat records for the same event.

### Orders

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `user_id` | Foreign key to Users |
| `status` | Pending, paid, cancelled, or failed |
| `total_amount` | Total order price |
| `created_at` | Order creation time |

### Order Items

This table connects orders to individual seats.

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `order_id` | Foreign key to Orders |
| `seat_id` | Foreign key to Seats |
| `price_at_purchase` | Price when ordered |

A database unique constraint on `seat_id` in Order Items prevents the same seat from being included in multiple orders. Cancelled or failed orders should not permanently occupy seats; the application must coordinate seat release with the order state.

### Relationships

- One user can have many orders.
- One event can have many seats.
- One order can have many order items.
- Each order item refers to one seat.
- Each seat belongs to one event.

## 5. Architecture and Preventing Double-Booking

### Architecture diagram

```text
Customers
    |
    v
Web Browser
    |
    v
CDN / Static File Hosting
    |
    v
Load Balancer
    |
    v
API Servers
    |
    +------> Authentication Service
    |
    +------> Waiting Room / Rate Limiter
    |
    +------> Cache (event details)
    |
    +------> Booking Service
                 |
                 v
          Relational Database
          (transactions and constraints)
                 |
                 v
          Payment Provider

API Servers ---> Queue / Background Workers
                         |
                         v
                 Email Notifications
```

### Component explanations

- **Web browser:** Lets customers browse events, select seats, and pay.
- **CDN and static hosting:** Deliver website files efficiently and reduce load on the backend.
- **Load balancer:** Distributes requests across multiple API servers.
- **API servers:** Validate requests and connect the website to backend services.
- **Waiting room and rate limiter:** Control incoming traffic and reduce overload during a big sale.
- **Cache:** Stores frequently requested event information. Seat availability must be confirmed against authoritative booking data before a hold or purchase.
- **Booking service:** Manages seat holds, orders, and booking rules.
- **Relational database:** Stores users, events, seats, and orders. Transactions and constraints protect booking correctness.
- **Payment provider:** Processes payments without storing raw card details in TicketHub.
- **Queue and background workers:** Handle email confirmations and other work that does not need to delay checkout.

### How double-booking is prevented

Two customers might click the same seat at almost exactly the same time. The backend must not trust the seat status displayed in either browser.

1. The booking service starts a database transaction.
2. It attempts to update the seat only if it is available or its previous hold has expired.
3. The database locks or atomically updates the relevant seat record so competing transactions cannot both successfully claim it.
4. The transaction records the hold owner and expiration time, then commits.
5. If another customer tries to hold the same seat, their update affects no row or fails the constraint check. The system tells them the seat is no longer available.
6. When checkout begins, the system verifies that the hold belongs to the customer and has not expired.
7. After payment is confirmed, the system marks the seat sold and finalizes the order in a transaction.

The unique constraint on `Order Items.seat_id` provides an additional safeguard against selling the same seat twice.

Payment processing needs special care because the payment provider and database do not share one ordinary database transaction. TicketHub should use idempotent payment requests, track payment status, and reconcile delayed or failed payments. A seat should not be sold to another customer while a valid purchase is being finalized.

## 6. Trade-offs

### Trade-off 1: Fairness versus speed

A virtual waiting room makes the system fairer and protects the backend, but customers may wait longer before browsing or purchasing. Letting everyone enter immediately may feel faster initially but can overload the system.

**Decision:** Use a waiting room during major sales and clearly communicate users' positions or waiting estimates.

### Trade-off 2: Strong consistency versus availability

Checking and updating seat availability in the relational database adds coordination and can slow down booking requests. However, relying only on cached seat status could allow two customers to believe they have booked the same seat.

**Decision:** Use the database as the source of truth for holds and purchases. Use caching for event information, not as the final authority for seat ownership.

### Trade-off 3: Seat-hold duration versus customer convenience

Long holds give customers more time to pay but prevent other customers from buying those seats. Short holds free seats quickly but may frustrate customers with slow connections or payment delays.

**Decision:** Start with a five-minute hold and monitor checkout completion and expiration rates.

## Conclusion

TicketHub can support two million registered users and handle a major ticket sale by separating browsing from booking, controlling traffic with a waiting room, scaling API servers horizontally, and using database transactions and constraints to protect seat ownership. Correctness and fairness are especially important when demand is much greater than the number of available seats.
