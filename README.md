# 💰 Expense Tracker AI

An intelligent and user-friendly **Expense Tracker AI** that helps users record, manage, categorize, and analyze their expenses. The application provides a simple dashboard to understand spending patterns and make better financial decisions.

## 🚀 Features

* 💸 **Add Expenses** – Record expenses with amount, category, date, and description.
* 📊 **Expense Dashboard** – View total expenses and spending summaries.
* 🏷️ **Expense Categorization** – Organize expenses into different categories.
* 🤖 **AI-Powered Insights** – Analyze spending patterns and generate useful financial insights.
* 📈 **Expense Analytics** – Understand spending through visual reports and summaries.
* 🔍 **Search & Filter** – Easily find expenses based on category, date, or other details.
* 📅 **Monthly Tracking** – Track and compare expenses across different months.
* 💾 **Data Management** – Store and manage expense records efficiently.
* 📱 **Responsive Interface** – Designed for a smooth experience across different screen sizes.

## 🛠️ Tech Stack

### Frontend

* React.js
* JavaScript

### Backend

* Java / Spring Boot
* REST APIs

### Database

* MongoDB

### AI / Analytics

* AI-based spending analysis
* Expense pattern detection
* Automated financial insights

### Tools

* Git & GitHub
* VS Code
* Postman

## 📂 Project Structure

```text
Expense-Tracker-AI/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   └── pom.xml
│
├── README.md
└── .gitignore
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shru-shh27/expense-tracker-ai.git
cd expense-tracker-ai
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will start using the Vite development server.

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Run the Spring Boot application:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE expense_tracker;
```

Update your database credentials in the backend configuration file.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

## 📊 How It Works

1. The user adds an expense.
2. The expense is stored in the database.
3. The application categorizes and processes the expense.
4. The dashboard updates the user's spending information.
5. The AI analyzes expense patterns.
6. Personalized spending insights are displayed to the user.

## 🤖 AI Insights

The AI component can help identify patterns such as:

* Highest spending categories
* Monthly spending trends
* Unusual increases in expenses
* Frequently used expense categories
* Potential areas where spending can be reduced

Example:

```text
💡 AI Insight

Your spending on food increased by 25% this month
compared to the previous month.
Consider setting a monthly food budget.
```

## 📈 Future Improvements

* [ ] User authentication and authorization
* [ ] AI-based budget recommendations
* [ ] Expense prediction
* [ ] Voice-based expense entry
* [ ] Receipt scanning using OCR
* [ ] Export expenses as PDF/CSV
* [ ] Email notifications
* [ ] Advanced financial reports
* [ ] Mobile application
* [ ] Cloud deployment

## 🎯 Objective

The main objective of Expense Tracker AI is to make **personal expense management easier and smarter** by combining traditional expense tracking with AI-powered analysis.

