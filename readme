# SlotSwapper – Peer-to-Peer Time Slot Scheduling

A full-stack web application that allows users to swap busy time slots with each other.  
Built for the **ServiceHive Full Stack Intern** technical challenge.

---

## 🌟 Features

### Core Functionality
- User Authentication – JWT-based signup/login
- Calendar Management – Create, view, and track events
- Swap Marketplace – Browse available slots from other users
- Swap Logic – Request, accept, and reject swaps with transaction safety
- Real-Time UI – Dynamic state updates without page refresh

### Technical Highlights
- RESTful API with proper status codes and error handling
- Database transactions ensuring atomic swap operations
- Authentication middleware securing all protected routes
- Responsive frontend offering a clean and intuitive experience

---

## 🛠 Tech Stack

**Backend:** Node.js, Express.js, SQLite3, JWT, bcryptjs  
**Frontend:** Vanilla JavaScript, HTML5, CSS3  
**Database:** SQLite (relational schema with integrity constraints)

---

## 📂 Project Structure

ServiceHive/
├── backend/
│ ├── middleware/
│ │ └── auth.js # JWT authentication
│ ├── routes/
│ │ ├── auth.js # Authentication endpoints
│ │ ├── events.js # Calendar CRUD endpoints
│ │ └── swaps.js # Core swap logic
│ ├── database.js # SQLite configuration
│ └── server.js # Express server setup
└── frontend/
├── css/ # Styling files
├── js/ # Frontend logic
└── *.html # Application pages



---

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation & Running

**Backend Setup**
cd backend
npm install
npm start

Server runs at http://localhost:5000


**Frontend Setup**
cd frontend

Serve using any static server
python -m http.server 8000

or
npx serve

Frontend runs at http://localhost:8000


---

## 📘 API Documentation

### Authentication
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | /api/auth/signup | Create new user account |
| POST | /api/auth/login | User login |

### Events
| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | /api/events | Get user's events |
| POST | /api/events | Create new event |
| PATCH | /api/events/:id/status | Update event status |
| DELETE | /api/events/:id | Delete event |

### Swaps
| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | /api/swaps/swappable-slots | Get available slots from other users |
| POST | /api/swaps/swap-request | Create swap request |
| POST | /api/swaps/swap-response/:id | Accept or reject swap request |
| GET | /api/swaps/my-requests | Get user's swap requests |

---

## ⚙️ Key Implementation Details

### Database Schema
- **Users** – Authentication and profile management  
- **Events** – Time slots with status (BUSY / SWAPPABLE / SWAP_PENDING)  
- **SwapRequests** – Tracks swap proposals and statuses  

### Swap Logic
- Atomic transactions ensure consistent state  
- Clear status transitions prevent race conditions  
- Secure ownership transfer on accepted swaps  

### Security
- JWT-based authentication for all protected routes  
- Input validation and robust error handling  
- Authorization checks for all user actions  

---

## 🧠 Design Decisions
- SQLite chosen for ease of setup and relational integrity  
- Vanilla JavaScript used to showcase pure frontend logic  
- RESTful API adhering to best practices  
- Transaction-based backend ensures safe concurrent swaps  

---

## 🚧 Future Enhancements
- Real-time notifications using WebSockets  
- Calendar grid view with drag-and-drop  
- Email alerts for swap updates  
- Conflict detection for overlapping events  

---

### Built with dedication and attention to detail for the ServiceHive Full Stack Intern challenge.