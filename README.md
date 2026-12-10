# Hospital Bed Management System (MVP)

A React + Vite web application for managing hospital bed availability and patient allocation. The project uses Supabase PostgreSQL for persistent bed records.

**Student:** Akash M  
**SRN:** R26EH801

## Project Description

The Hospital Bed Management System provides a central dashboard for hospital staff to monitor ward capacity, view bed records, and perform common bed-management operations. It helps staff identify available beds and maintain bed status information.

## Technologies Used

- React 19
- JavaScript (ES modules) and JSX
- Vite 8
- CSS
- Supabase JavaScript client
- Supabase PostgreSQL database
- lucide-react icons

## Features

- Dashboard totals for total, available, occupied, and reserved beds
- Overall bed occupancy percentage
- Bed table with status indicators
- Search by bed number or patient name
- Filters by ward and bed status
- Add beds in General Ward, ICU, Emergency, or Pediatrics
- Allocate a patient to an available bed
- Reserve an available bed with an optional patient name
- Release an occupied bed and clear the patient name
- Delete non-occupied beds; occupied beds cannot be deleted
- Duplicate bed-number validation
- Refresh bed records from Supabase

## Project Structure

```text
hospital_managment_system/
├── public/
├── src/
│   ├── components/
│   │   ├── BedModal.jsx
│   │   ├── BedTable.jsx
│   │   ├── Sidebar.jsx
│   │   └── StatCard.jsx
│   ├── lib/
│   │   └── supabase.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .env.example
├── index.html
├── package.json
├── supabase.sql
└── vite.config.js
```

## Setup and Execution Instructions

### 1. Requirements

- Node.js (LTS version recommended)
- npm
- A Supabase project

### 2. Clone the repository

```bash
git clone https://github.com/akashm6688/hospital_managment_system.git
cd hospital_managment_system
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure Supabase

1. Create a project in Supabase.
2. Open the Supabase SQL Editor.
3. Run the SQL statements in [supabase.sql](./supabase.sql). This creates the `beds` table and inserts 15 sample bed records.
4. Copy `.env.example` to a new file named `.env`.
5. Set the Supabase project URL and anon/publishable key in `.env`:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Use the anon/publishable key intended for client applications. **Never place a Supabase service_role key in frontend code or commit private credentials.**

### 5. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### 6. Create a production build

```bash
npm run build
npm run preview
```

## Bed Statuses and Wards

- **Statuses:** `available`, `occupied`, `reserved`
- **Wards:** General Ward, ICU, Emergency, Pediatrics
- **Sample data:** 15 bed records are inserted by `supabase.sql`

## Notes

This is an academic MVP. Configure appropriate Supabase Row Level Security policies and authentication before exposing real patient information or using the system in a live hospital. Do not use real patient data in a public demonstration repository.
