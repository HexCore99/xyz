# EventHive

EventHive is an event ticket booking database built with PostgreSQL. Users can book and cancel tickets, while organizers can create and manage events.

The database uses constraints and triggers to handle seat availability, booking validation, price calculation, and timestamps.

## Database Design

There are three tables in the database:

- `users` — Stores user information and roles (attendee or organizer).
- `events` — Stores event details, ticket prices, seat availability, and organizer information.
- `bookings` — Stores booking information, ticket quantities, total prices, and booking statuses.

## Table Relationships

- **Users and Events (1:N):** An organizer can create multiple events, but each event belongs to one organizer.
- **Users and Bookings (1:N):** A user can make multiple bookings, but each booking belongs to one user.
- **Events and Bookings (1:N):** An event can have multiple bookings, but each booking is associated with one event.
- **Users and Events (M:N):** A user can attend multiple events, and an event can have multiple attendees. This relationship is maintained through the bookings table.

## Business Rules

I used PostgreSQL constraints and triggers to implement the following rules:

- Prevent organizers from booking their own events.
- Initialize and manage available seats.
- Reject bookings when there are insufficient seats.
- Restore seats when a booking is cancelled.
- Calculate the total price at the time of booking.
- Keep previous booking totals unchanged when event prices change.
- Automatically update timestamps when records are modified.

## SQL Queries

The `queries.sql` file contains four queries:

1. Display the booking history, including cancelled bookings.
2. Find events that have never received a booking.
3. Find available tech events from the specified date and time.
4. Calculate ticket sales and revenue for events with more than two confirmed bookings.

## Technologies

- PostgreSQL
- SQL
- PL/pgSQL
