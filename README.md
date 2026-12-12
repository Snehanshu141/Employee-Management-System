# Employees Management System (EMS)

> [!IMPORTANT]
> Note: This project is currently under development. All the relevant details will be updated as the project progresses.

## 🚀 Project Overview
The Employees Management System (EMS) is a robust, full-stack web application designed to streamline and optimize employee management processes for small- to medium-sized organizations. 
Built on the MERN stack (MongoDB, Express.js, React.js, Node.js), the EMS provides a seamless, user-friendly experience for employees and HR professionals alike.

## Early Screenshots

### EMS Entry Page : 

![EMS Entry](https://github.com/user-attachments/assets/75dc7a8d-d816-4597-b89c-6ade8998afd9)

### EMS HR Sign Up : 

![EMS HR-Sign up](https://github.com/user-attachments/assets/3f576691-78fb-4e66-b409-bd9ed9a1eb2c)

### EMS HR Login : 

![EMS HR-login](https://github.com/user-attachments/assets/c9156026-cd16-4423-a7da-ddc2bdad053e)

### EMS HR Dashboard : 

![HR-Dashboard](https://github.com/user-attachments/assets/ca4c14e0-dcfd-41b2-83cd-1ad67a474142)

### EMS HR Employees Page : 

![Employees-Data](https://github.com/user-attachments/assets/b84d5027-1cc2-4083-aa89-770db32a2b39)

### EMS HR Departments Page : 

![Department-Data](https://github.com/user-attachments/assets/30606767-745a-4898-bb44-4dd453a5db24)

### EMS HR Departments Data : 

![Department-Data](https://github.com/user-attachments/assets/b21a4de2-1993-463f-99e2-c699ea07e0ec)


## 🌟 Key Features

### 1. Role-Based Access Control (RBAC)

* Employee Role: Employees can access personalized dashboards to view their attendance, salaries, notices, and other relevant details.

* HR Role: HR professionals can manage employees, approve leaves, issue notices, and oversee recruitment with advanced controls.

### 2. User Authentication & Authorization

* Secure login system using JWT-based authentication.

* Role-based permissions ensure sensitive data and functionalities are accessed only by authorized users.

### 3. Attendance Management

* Real-time tracking of employee attendance with detailed records.

* Customizable attendance reports for HR and management review.

### 4. Leave Management

* Employees can easily apply for leaves via their dashboard.

* HRs can view, approve, or reject leave requests with appropriate justifications.

### 5. Salary Management

* Employees can access detailed breakdowns of their salaries.

* HRs can manage and generate payroll efficiently.

### 6. Dynamic Notifications System

* Employees receive real-time notifications for company updates, salary releases, and approvals.

* Custom notices can be created and sent by HR.

### 7. Email Transactions

* Automated email system for:

* Password recovery.

* Welcome onboarding emails.

* Notifications for leave and attendance updates.

### 8. Corporate Calendar

* Unified calendar to track company holidays, meetings, and important events.

* Employees and HRs can view and manage the corporate calendar efficiently.

### 9. Employee & Department Management

* HRs can manage departments, add or remove employees, and assign roles dynamically.

* Detailed records of employee profiles and departmental insights.

### 10. Recruitment & Interview Insights

* HRs can track recruitment progress and manage candidate pipelines.

* Insights into interview outcomes and potential hires.

## 💡 Problem Solved

The EMS addresses key challenges faced by small to medium-sized organizations, such as:

* Inefficient Employee Management: By automating attendance, leave, and salary management.

* Communication Gaps: Through dynamic notifications and a centralized corporate calendar.

* Security Concerns: By implementing robust RBAC and secure authentication systems.

* Recruitment Bottlenecks: By providing streamlined tools for HRs to manage recruitment workflows.

## 🔧 Tech Stack

* Frontend: React.js, Redux.js, Tailwind CSS, ShadCN UI Library

* Backend: Node.js, Express.js, RESTful APIs

* Database: MongoDB (NoSQL)

* Authentication: JSON Web Tokens (JWT)

* Version Control: Git, GitHub

## 📦 Installation & Setup

### Prerequisites

* Node.js 18.11 or later and npm
* MongoDB Community Server running locally, or a MongoDB Atlas connection URI
* Git

### 1. Install dependencies

From the project root, install each app's dependencies:

```powershell
cd server
npm install
cd ..\client
npm install
```

### 2. Configure MongoDB and the server

The server reads `server/.env`. Start MongoDB locally and use the default URI below, or replace it with your MongoDB Atlas URI. In Atlas, create a database user and allow your development machine's IP address; URL-encode special characters in the password.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/employee_management_system
PORT=5000
CLIENT_URL=http://localhost:5173
JWT_SECRET=replace-with-a-random-secret
MAILTRAP_TOKEN=replace-with-your-mailtrap-token
```

Generate a secret for `JWT_SECRET` with:

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Email verification and password-reset emails require a Mailtrap token. Keep `.env` files private; they are ignored by Git.

### 3. Configure the frontend

Create `client/.env` with:

```dotenv
VITE_EMPLOYEE_API=http://localhost:5000
```

### 4. Run the application

Start the backend in one terminal:

```powershell
cd server
npm run server
```

Start the frontend in another terminal:

```powershell
cd client
npm run dev
```

Open the Vite URL shown in the frontend terminal (normally `http://localhost:5173`). The backend connects to MongoDB before it starts accepting requests.


## 🚀 Future Enhancements

* Analytics Dashboard: Advanced analytics for HR and management.

* Third-Party Integrations: Integration with tools like Slack and Zoom.


## 🙌 Contributing

We welcome contributions to enhance the EMS! Feel free to fork the repository and submit pull requests.


### Roadmap

Phase 1: Implement core employee features (Dashboard, Attendance, Salary Information).

Phase 2: Develop HR functionalities (Employee Management, Leave Approvals).

Phase 3: Add advanced features like Recruitment and Interview Insights.

Phase 4: Optimize for scalability and deploy a production-ready version.



## 🧑‍💻 Authors & Acknowledgments

Darsh Jogi: Project Lead and Software Engineer

Special Thanks: To all contributors and testers who made this project possible.


## 📄 License

This project is licensed under the MIT License.

## 📬 Contact

For any questions or support, feel free to reach out:

Email: darshjogi001@gmail.com

LinkedIn: [Darsh Jogi](https://www.linkedin.com/in/darsh-jogi-info/).

Thank you for visiting the Employees Management System (EMS) project! We hope it provides valuable insights into how technology can simplify employee management.
