# Team Task Manager

A full-stack project and task management application designed to help teams organize workflows, track progress, and collaborate seamlessly. Built with a modern MERN stack (MongoDB, Express, React, Node.js), it handles everything from secure authentication to project grouping with a highly responsive, user-friendly interface.

## Live Demo & Repositories

**Live Applications:**
- 🌐 **Frontend (Vercel):** [task-frontend-xi-kohl.vercel.app](https://task-frontend-xi-kohl.vercel.app/)
- ⚙️ **Backend API (Render):** [task-backend-gkwi.onrender.com](https://task-backend-gkwi.onrender.com/)

**Source Code Repositories:**
- 📁 **Main Repository:** [task-Manager](https://github.com/Shivamsingh2004/task-Manager)
- 🖥️ **Frontend Repository:** [task-frontend](https://github.com/Shivamsingh2004/task-frontend)
- 🗄️ **Backend Repository:** [task-Backend](https://github.com/Shivamsingh2004/task-Backend)

## Core Features

- 🔐 **Role-Based Authentication:** Secure JWT-based login with distinct User and Admin roles. Stateless authentication allows for easy backend scaling.
- 🗂️ **Project Management:** Group tasks into distinct projects. Admins can create projects and manage team members securely.
- ✅ **Task Tracking & Assignment:** Add tasks to projects, assign them to team members, set due dates, and update statuses (e.g., mark as done).
- 📊 **Interactive Dashboard:** A clean, centralized overview of your personal workload, upcoming tasks, and general progress.
- 📝 **Activity Logs:** View a history of recent actions and updates within specific projects.
- 📱 **Fully Responsive UI:** Built with Tailwind CSS for an optimized experience across all screen sizes.
- 🌐 **Cross-Origin Support (CORS):** Backend is natively configured to securely accept requests from the frontend regardless of hosting domains.

## API Reference

Below are the primary REST API endpoints available in the backend:

**Authentication** (`/api/auth`)
- `POST /signup` - Register a new user account
- `POST /login` - Authenticate a user and receive a JWT
- `GET /me` - Retrieve the currently authenticated user's profile

**Projects** (`/api/projects`)
- `GET /` - Retrieve all projects the current user is a part of
- `POST /` - Create a new project *(Admin Only)*
- `GET /:id` - Retrieve specific project details
- `PUT /:id` - Update project details *(Admin Only)*
- `POST /:id/add-member` - Add a user to a project *(Admin Only)*
- `POST /:id/remove-member` - Remove a user from a project *(Admin Only)*

**Tasks** (`/api/tasks`)
- `GET /dashboard` - Get task statistics and overview for the dashboard
- `GET /my-tasks` - Get all tasks assigned to the current user
- `GET /project/:projectId` - Get all tasks belonging to a specific project
- `GET /activity/:projectId` - View recent activity logs for a project
- `POST /` - Create a new task *(Admin Only)*
- `PUT /:id` - Update a task's details
- `PUT /:id/mark-done` - Toggle a task's completion status
- `DELETE /:id` - Delete a task *(Admin Only)*

## Tech Stack

**Frontend**
- React 18 (via Vite)
- React Router DOM for navigation
- Axios for API requests
- Tailwind CSS for styling

**Backend**
- Node.js & Express.js
- MongoDB & Mongoose for database modeling
- JSON Web Tokens (JWT) & bcryptjs for secure authentication
- CORS & Dotenv for environment management

---

## Getting Started

Follow these instructions to get the project up and running on your local machine for development and testing.

### Prerequisites

Ensure you have the following installed:
- Node.js (v16 or higher)
- MongoDB (Local instance or MongoDB Atlas cluster)
- Git

### Clone the Repository

```bash
git clone <your-repository-url>
cd team-task-manager
```

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file based on the provided `.env.example`:
   ```env
   PORT=10000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_super_secret_jwt_key
   ```
4. Start the backend development server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the frontend root and add your backend API URL:
   ```env
   VITE_API_URL=http://localhost:10000
   ```
4. Start the frontend development server:
   ```bash
   npm run dev
   ```

The application should now be running. The frontend will typically be accessible at `http://localhost:5173` and the backend API at `http://localhost:10000`.

---

## Architecture & Deployment Approach

This application follows a decoupled client-server architecture, ensuring that the frontend and backend can scale independently and maintain clean separation of concerns.

- **Frontend (Vercel):** The React frontend is deployed on Vercel to take advantage of its global edge network, ensuring fast, reliable load times. Vite is used to build an optimized production bundle.
- **Backend (Render):** The Node.js/Express backend is hosted on Render, which natively supports continuous deployment from GitHub and provides an easy-to-monitor environment.

**Deployment Prerequisites:**
Make sure to set your respective environment variables (`MONGO_URI`, `JWT_SECRET`, and `VITE_API_URL`) in your cloud provider's dashboard before deploying. This ensures secure communication and database access without exposing credentials in the source code.

---

## Contributing

Contributions, issues, and feature requests are welcome. 
If you want to contribute, please fork the repository and create a pull request with your changes.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open-source and available under the MIT License.

---

## Connect with Me

- **LinkedIn:** [Shivam Singh](https://www.linkedin.com/in/shivam-singh2004/?trk=public-profile-join-page)
- **GitHub:** [Shivamsingh2004](https://github.com/Shivamsingh2004)
