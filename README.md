Java Spring MVC Technical Assessment
– Task Management API

Role: Java Backend Developer
Time Allocation: 1 week
Objective
Build a task management backend API that allows users to create,
update, delete, and retrieve tasks. It must include functionality that
demonstrates database integration, asynchronous/parallel processing,
and be hosted publicly for testing.
Core Requirements
1. REST API
• Register and authenticate a user
• Create a task
• List all tasks by the logged-in user
• Update a task (title, description, status)
• Delete a task
• Bulk-create tasks using a JSON array (for parallel processing test)
2. Database Integration
Use any SQL-based database (MySQL, PostgreSQL, H2, etc.). Each task
should include:
• id
• title
• description
• status
• created_at
• due_date
• user_id
3. Asynchronous / Parallel Processing
Implement an endpoint POST /tasks/bulk-process that:

• Accepts a large payload (e.g., 1000+ tasks)
• Processes each task asynchronously using a thread pool
• Stores and returns processing results (success/failure) for each task
4. Hosting Requirement
Must be publicly accessible. Suggested platforms: Render, Railway, or any
self-hosted VPS/cloud.
5. Authentication
Use JWT or session-based login. Secure all task-related endpoints (only
accessible by the owner).
6. Bonus Features (Optional)
• WebSocket endpoint to push task status updates (real-time)
• Scheduled cleanup of expired tasks (e.g., older than 30 days)
• Task search/filtering by keyword and status
• API rate limiting per user
Submission Requirements
1. Code Repository
• Clean Git history with meaningful commits
• README with setup instructions
• Dependencies clearly listed
• Build and run instructions
• No sensitive information should be committed
• Set to private access and grant access to
cheekim.lim@tunetalk.com & nicholas.wan@tunetalk.com
2. Documentation (Include in README)
• Architecture & technology choices
• Asynchronous handling strategy
• Limitations & areas for improvement
