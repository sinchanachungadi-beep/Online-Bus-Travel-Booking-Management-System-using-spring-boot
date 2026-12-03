# RouteOne — Online Bus Ticket Booking & Fleet Management System

An upgraded, full-stack Online Bus Ticket Booking Management System built on the existing **Spring Boot 3.3.5**, **MySQL**, **HTML5/CSS3**, **Bootstrap 5**, **Chart.js**, and **Vanilla JavaScript** architecture.

## Key Features

### Customer Experience
- **Modern Search & Hero Interface:** Search available buses by source, destination, and journey date with city autocomplete, swap cities, and quick date chips.
- **Bus Search & Filters:** Filter results by bus type (`AC`, `Non-AC`, `Sleeper`, `Seater`) and sort by departure time, fare, or available seats. Displays operator, bus number, timings, duration, boarding/dropping points, live available seats, and fare.
- **Interactive Seat Selection:** Realistic 2+2 Seater and dual-deck 2+1 Sleeper layouts with Driver Position indicator, color-coded seats (Green = Available, Red = Booked, Blue = Selected), multi-seat selection, and live fare calculation.
- **Customer Details & Direct Confirmation (No Payment):** Auto-transfers selected bus, route, date, and seats; collects contact details plus individual passenger info (name, age, gender) per seat; confirms booking atomically in MySQL without any payment gateway.
- **Official Bus Ticket & Real PDF Download:** Generates a printable boarding-pass style ticket with unique PNR/Booking ID and downloads a genuine `.pdf` ticket (`GET /api/v1/bookings/{bookingCode}/ticket.pdf`).
- **My Bookings & Contact Us:** Customers can retrieve their booking history by PNR, registered mobile number, or email; view complete ticket/passenger/seat/fare details; download PDFs; and cancel or permanently delete their own bookings. Edit requires matching the booking's registered mobile number or email and supports journey date, contact details, passenger names, ages, genders, and seat numbers. Seat conflicts are validated before changes are committed; deletion/cancellation releases reserved seats.

### Admin Portal (`admin` / `admin123`)
- **Operations Dashboard:** Live database KPIs (Total Bookings, Confirmed, Cancelled, Total Passengers, Available Buses, Active Seats Booked) and interactive Chart.js visualizations.
- **Complete Booking Records & 8-Criteria Search:** Search and filter simultaneously by Passenger Name, Mobile Number, Booking ID/PNR, Source, Destination, Journey Date, Booking Date, and Status.
- **Edit Booking:** Modify passenger details, contact info, bus/route, journey date, and seats using an interactive seat picker with live conflict checks, automatic seat release/allocation, and fare recalculation.
- **Cancel & Permanent Delete:** Cancel bookings (status → `CANCELLED`, seats released immediately) or permanently delete records with confirmation dialogs and registered-contact verification.
- **Manage Buses, Customers & Reports:** Full fleet CRUD, aggregated customer directory, route analytics, CSV export, and customer inquiry viewer.

# Project Link  :https://bus-booking-app-production-2c621f06.up.railway.app/#home


<img width="1778" height="902" alt="Screenshot 2026-12-02 213502" src="https://github.com/user-attachments/assets/b5a2ad6f-e245-4af1-b265-7184b5fdeb2a" />
<img width="1835" height="893" alt="Screenshot 2026-12-02 213542" src="https://github.com/user-attachments/assets/19d5abb3-dbd3-4680-8c97-03295f0520eb" />
<img width="1848" height="897" alt="Screenshot 2026-12-02 213631" src="https://github.com/user-attachments/assets/e820cd9b-c5f6-4a2e-884f-0ee59f56a904" />
<img width="1881" height="735" alt="Screenshot 2026-12-03 073056" src="https://github.com/user-attachments/assets/57a02465-f8d9-4a1a-a842-bd05ddcc42f9" />
<img width="1892" height="912" alt="Screenshot 2026-12-03 073151" src="https://github.com/user-attachments/assets/2d2ca222-64d9-41ba-8199-dc2ab01b6c01" />

