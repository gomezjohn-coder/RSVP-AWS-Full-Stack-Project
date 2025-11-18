# 🎉 RSVP – AWS Full-Stack Application

A full-stack event management application built on AWS serverless architecture that allows users to browse events, view details and statistics, and submit RSVPs.

## 🏗️ Architecture Overview
Frontend → API Gateway → Lambda → MySQL + DynamoDB → S3 + CloudFront


## 📋 Features
- **Event Discovery**: Browse all available events with detailed information
- **Real-time Statistics**: View RSVP counts and attendee metrics
- **RSVP System**: Submit and manage event registrations
- **Serverless Backend**: Fully serverless architecture using AWS Lambda
- **Scalable Storage**: Hybrid database approach with MySQL and DynamoDB
- **CDN Distribution**: Global content delivery via CloudFront

## 🛠️ Tech Stack
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js, AWS Lambda
- **API**: AWS API Gateway
- **Databases**: MySQL (RDS), DynamoDB
- **Storage & CDN**: S3, CloudFront
- **Infrastructure**: AWS Serverless Architecture

## 📁 Project Structure
.
├── index.html # Main application UI
├── style.css # Styling and responsive design
├── app.js # Entry script (loads events)
├── events.js # Event logic, modal handling, and RSVP functionality
├── utils.js # API helpers and data formatters
├── index.js # Lambda backend handler
├── database-notes.txt # SQL schema and commands
├── package.json # Dependencies and scripts
├── package-lock.json # Locked dependencies
└── .gitignore # Git ignore rules


## ⚙️ Configuration

### Backend (Lambda)
Set the following environment variables in your Lambda configuration:

| Variable | Example | Description |
|----------|---------|-------------|
| `REGION` | `ap-southeast-1` | AWS region |
| `DB_HOST` | `mydb.xxxxx.rds.amazonaws.com` | MySQL host endpoint |
| `DB_USER` | `admin` | MySQL username |
| `DB_PASS` | `********` | MySQL password |
| `DB_NAME` | `eventsdb` | MySQL database name |

### Installation
```bash
npm install
🔌 API Endpoints
Method	Path	Purpose
GET	/events	Fetch all events
GET	/event/{event_id}	Fetch single event details
GET	/stats/{event_id}	Get RSVP counts and statistics
GET	/attendees/{event_id}	Get attendee list
POST	/rsvp	Submit RSVP
Ensure CORS is properly configured for cross-origin requests.

🌐 Hosting (S3 + CloudFront)
Upload Frontend: Deploy all frontend files (index.html, .css, .js) to S3 bucket

Create Distribution: Set up CloudFront distribution pointing to the S3 bucket

Configure Root: Set Default Root Object to index.html

🔄 Frontend Updates & Cache Management
When updating HTML, CSS, or JS files and uploading to S3, CloudFront may serve cached content.

CloudFront Cache Invalidation
Navigate to CloudFront → your distribution → Invalidations → Create invalidation

Enter invalidation path:


/*
Wait for status to show Completed

Hard refresh your site:

Windows: Ctrl + F5

Mac: Cmd + Shift + R

🎯 Key Learnings
Serverless Architecture: Implementing scalable serverless solutions with AWS Lambda

API Design: Creating RESTful APIs with proper error handling and CORS configuration

Database Integration: Working with both relational (MySQL) and NoSQL (DynamoDB) databases

Cloud Deployment: Configuring S3, CloudFront, and API Gateway for production hosting

Cache Management: Understanding CDN caching and invalidation strategies
