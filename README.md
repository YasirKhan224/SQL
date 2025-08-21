✈️ Airline Database Project

📝 Overview

The AirlineDB is a sample relational database used to teach and practice SQL. It contains flight-related data such as transactions, tickets, bookings, airports, and flight schedules. The schema models a real-world airline system where bookings, ticketing, boarding, and flights are interconnected.

One Booking can include several passengers, with each passenger receiving a separate Ticket.

Each Ticket has a unique number and contains passenger details. (For simplicity, each passenger is treated as unique).

A ticket may include multiple flight segments (ticket_flights) if there are connecting flights or round trips.

Each Flight (flights) goes from one Airport (airports) to another.

At check-in, the passenger is issued a Boarding Pass (boarding_passes) with a unique seat assignment.

The number and distribution of Seats (seats) depend on the aircraft model (aircrafts) performing the flight.

It is assumed every aircraft model has a single cabin configuration.

❓ Problem Statement

As part of this project, I worked on various business and operational queries to analyze the airline data. Some of the key problems solved include:

How many tickets are there without boarding passes?

Represent the book_date column in yyyy-mm-dd format using the Bookings table.

Identify the most popular product in each store based on quantity sold.

Compare sales performance across all stores on a quarterly basis, calculate total sales per store, and rank them.

Rank airports based on the number of flights departing from them.

These queries helped in simulating real-world reporting and analysis tasks such as ticket utilization, sales benchmarking, and airport traffic analysis.

📊 Database Schema

The AirlineDB schema consists of the following main tables:

Bookings – Booking reference, booking date, total amount.

Tickets – Ticket details including passenger information.

Ticket_Flights – Flight segments included in a ticket.

Flights – Flight schedule, departure/arrival airports, status.

Airports_Data – Airport codes, names, locations, and timezones.

Boarding_Passes – Boarding pass with seat number and ticket reference.

Aircrafts_Data – Aircraft model, code, and range.

Seats – Seat allocation and travel classes for aircrafts.

🛠️ Tools & Skills Used

SQL (Joins, Aggregations, Ranking, Window Functions, Query Optimization)

Data Analysis – Ticket utilization, airport ranking, sales benchmarking

Data Formatting – Date conversions, conditional logic

✅ Key Learnings

Designed and optimized SQL queries for real-world airline business use cases.

Improved understanding of relational schemas and data dependencies.

Practiced data-driven problem-solving: airport performance, sales analysis, and ticket utilization tracking.
