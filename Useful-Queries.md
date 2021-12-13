# Get users and paid amounts for a production
For a given production, gets a list of users with paid bookings, detailing their name, their email, the number of tickets they paid for and the total amount they paid (this is the amount that left their card, aka the booking total)
```sql
SELECT
    users.first_name, users.last_name, users.email,
    sum(tickets.ticketsCount),
    sum(bookingTotalPrice)
FROM uobtheatre.public.bookings_booking as booking
RIGHT JOIN
    (SELECT id, production_id FROM uobtheatre.public.productions_performance WHERE production_id = <PRODUCTION ID HERE>) -- Select production
        as performance on booking.performance_id = performance.id
LEFT JOIN uobtheatre.public.users_user as users on users.id = booking.user_id
LEFT JOIN (
     select count(*) as ticketsCount, booking_id from bookings_ticket group by booking_id
    ) as tickets on tickets.booking_id = booking.id
LEFT JOIN (
     select sum(value)as bookingTotalPrice, pay_object_id
        from payments_payment
        group by pay_object_id
    ) pp on booking.id = pp.pay_object_id
WHERE booking.status = 'PAID'
group by users.email, users.first_name, users.last_name
```
