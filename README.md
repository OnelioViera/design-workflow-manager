# CAD Tracker - Design Workflow Manager

A workflow management system for tracking AutoCAD design jobs at Lindsay Precast.

## Features

- Track design jobs through various workflow stages
- Manage customer information
- Generate PDF reports
- Print job details
- Stage history tracking

## Setup

1. Create a `.env.local` file with your MongoDB connection string:
   ```
   MONGODB_URI="your_mongodb_connection_string"
   ```

2. Open `index.html` in a web browser or deploy to Vercel/Netlify

## Workflow Stages

- Preliminary
- Ready to Submit
- Submitted
- Revisions (1-4)
- Approved
- Production

## Technology Stack

- React 18 (via CDN)
- html2pdf.js for PDF generation
- MongoDB Atlas for data storage (ready for backend integration)
