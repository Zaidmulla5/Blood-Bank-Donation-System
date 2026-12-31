# Blood Bank Donation System

A structured data management system designed to organize blood donor records and blood requirement requests in one place. Records are indexed by **blood group** to make finding eligible donors fast and reliable, with a focus on simple data entry, quick retrieval, and inventory visibility.

## Key Features
- **Blood-Group Structured Records:** Quickly filter and match available donors by blood group (`A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, `O-`) and city.
- **Donor & Request Management:** Centralized registration for donors and tracking of hospital/patient blood requests.
- **SQL Database Schema (`schema.sql`):** Normalized relational tables with analytical queries for blood stock availability and donor counts.
- **Python + SQLite Engine (`app.py`):** Command-line utility for adding donors, searching by blood group, logging requests, and viewing stock summaries.
- **Interactive Web UI (`index.html`):** Clean browser interface for instant donor entry and blood-group filtering.

## Tech Stack
- **Database:** SQL / SQLite
- **Backend / Analytics:** Python 3
- **Frontend:** HTML5, CSS3, JavaScript

## Project Structure
- `schema.sql` — Relational database schema (`donors`, `blood_requests`) and reporting SQL queries.
- `app.py` — Working Python + SQLite application demonstrating donor registration, blood-group search, and summary analytics.
- `index.html` — Lightweight web interface for managing donor records and blood requirements.

## Quick Start
```bash
python3 app.py
```
Or open `index.html` directly in your browser to test the web interface.
