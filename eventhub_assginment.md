এখানে তোমাকে একাধিক Table-এর Data একসঙ্গে নিয়ে কাজ করতে হবে।
Task 05 — Complete Booking Information
প্রতিটি Booking-এর সঙ্গে Attendee Name, Event Title এবং Organizer Name বের করো।

Requirements:
- Booking ID অনুযায়ী Ascending Order।
- Organizer Name অবশ্যই দেখাতে হবে।
- একই users Table-কে দুইবার JOIN করতে হবে।
Required Columns:

booking_id, attendee_name, event_title, organizer_name, tickets_booked, status

Concepts: INNER JOIN, Multiple JOIN, Table Alias

বিশেষ Challenge: এখানে users Table-কে একবার Attendee-এর জন্য এবং আরেকবার Organizer-এর জন্য ব্যবহার করতে হবে। দুইবার Alias দিতে হবে।

-- task 5

select
  b.id as booking_id,
  attendee.name as attendee_name,
  e.title as event_title,
  organizer.name as organizer_name,
  b.tickets_booked as tickets_booked,
  b.status as status
from bookings as b
join events as e
  on e.id=b.event_id

join users as attendee 
  on attendee.id = b.attendee_id

join users as organizer 
  on organizer.id = e.organizer_id

order by b.id asc
