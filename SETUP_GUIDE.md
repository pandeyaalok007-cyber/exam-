# Complete React + Node.js + MySQL + Git Setup Guide

## PART 1: PROJECT STRUCTURE SETUP

### Step 1: Create Main Project Folder
```
Create folder: C:\Users\Aalok kumar pandey\MyReactApp
```

### Step 2: Create React Frontend
Open VS Code Terminal and run:
```bash
cd C:\Users\Aalok kumar pandey\MyReactApp
npx create-vite@latest reactapp -- --template react
cd reactapp
npm install
```

### Step 3: Create Node.js Backend
In VS Code Terminal (new terminal in parent folder):
```bash
cd C:\Users\Aalok kumar pandey\MyReactApp
mkdir backend
cd backend
npm init -y
npm install express mysql2 cors dotenv
```

---

## PART 2: DATABASE SETUP (MySQL)

### Step 4: Create MySQL Database and Table
Open MySQL Command Line or MySQL Workbench and run these queries:

```sql
-- Create Database
CREATE DATABASE crud_app;
USE crud_app;

-- Create Users Table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);

-- Insert Sample Data
INSERT INTO users (name, email, age) VALUES ('John', 'john@example.com', 25);
INSERT INTO users (name, email, age) VALUES ('Sarah', 'sarah@example.com', 28);

-- View All Data
SELECT * FROM users;
```

---

## PART 3: BACKEND SETUP (Node.js + Express)

### Step 5: Create Backend Files

**File: C:\Users\Aalok kumar pandey\MyReactApp\backend\.env**
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password_here
DB_NAME=crud_app
PORT=5000
```

**File: C:\Users\Aalok kumar pandey\MyReactApp\backend\server.js**
```javascript
const express = require('express');
const mysql = require('mysql2');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

// Database Connection
const db = mysql.createConnection({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
});

db.connect((err) => {
    if (err) {
        console.log('Database connection failed:', err);
        return;
    }
    console.log('Connected to MySQL Database');
});

// GET - Read All Users
app.get('/users', (req, res) => {
    db.query('SELECT * FROM users', (err, results) => {
        if (err) return res.status(500).json(err);
        res.json(results);
    });
});

// POST - Create User
app.post('/users', (req, res) => {
    const { name, email, age } = req.body;
    const query = 'INSERT INTO users (name, email, age) VALUES (?, ?, ?)';
    db.query(query, [name, email, age], (err, result) => {
        if (err) return res.status(500).json(err);
        res.json({ id: result.insertId, name, email, age });
    });
});

// PUT - Update User
app.put('/users/:id', (req, res) => {
    const { name, email, age } = req.body;
    const query = 'UPDATE users SET name = ?, email = ?, age = ? WHERE id = ?';
    db.query(query, [name, email, age, req.params.id], (err) => {
        if (err) return res.status(500).json(err);
        res.json({ message: 'User updated' });
    });
});

// DELETE - Delete User
app.delete('/users/:id', (req, res) => {
    const query = 'DELETE FROM users WHERE id = ?';
    db.query(query, [req.params.id], (err) => {
        if (err) return res.status(500).json(err);
        res.json({ message: 'User deleted' });
    });
});

app.listen(process.env.PORT, () => {
    console.log(`Server running on port ${process.env.PORT}`);
});
```

**File: C:\Users\Aalok kumar pandey\MyReactApp\backend\package.json** (update scripts)
```json
{
  "scripts": {
    "start": "node server.js"
  }
}
```

### Step 6: Test Backend
Open terminal in backend folder and run:
```bash
npm start
```
You should see: `Connected to MySQL Database` and `Server running on port 5000`

---

## PART 4: FRONTEND SETUP (React)

### Step 7: Create React CRUD Component

**File: C:\Users\Aalok kumar pandey\MyReactApp\reactapp\src\App.jsx**
```javascript
import { useState, useEffect } from 'react';
import './App.css';

function App() {
    const [users, setUsers] = useState([]);
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [age, setAge] = useState('');
    const [editId, setEditId] = useState(null);

    const API = 'http://localhost:5000';

    // Read Users
    useEffect(() => {
        fetch(`${API}/users`)
            .then(res => res.json())
            .then(data => setUsers(data));
    }, []);

    // Create User
    const handleCreate = (e) => {
        e.preventDefault();
        if (editId) {
            // Update
            fetch(`${API}/users/${editId}`, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ name, email, age })
            }).then(() => {
                setUsers(users.map(u => u.id === editId ? { id: editId, name, email, age } : u));
                resetForm();
            });
        } else {
            // Create
            fetch(`${API}/users`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ name, email, age: parseInt(age) })
            }).then(res => res.json())
            .then(data => {
                setUsers([...users, data]);
                resetForm();
            });
        }
    };

    // Delete User
    const handleDelete = (id) => {
        fetch(`${API}/users/${id}`, { method: 'DELETE' })
            .then(() => setUsers(users.filter(u => u.id !== id)));
    };

    // Edit User
    const handleEdit = (user) => {
        setName(user.name);
        setEmail(user.email);
        setAge(user.age);
        setEditId(user.id);
    };

    const resetForm = () => {
        setName('');
        setEmail('');
        setAge('');
        setEditId(null);
    };

    return (
        <div className="container">
            <h1>User Management</h1>

            {/* Form */}
            <form onSubmit={handleCreate} className="form">
                <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Name" required />
                <input value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" required />
                <input value={age} onChange={(e) => setAge(e.target.value)} type="number" placeholder="Age" required />
                <button type="submit">{editId ? 'Update' : 'Add'} User</button>
                {editId && <button onClick={resetForm} type="button">Cancel</button>}
            </form>

            {/* User List */}
            <table className="table">
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Name</th>
                        <th>Email</th>
                        <th>Age</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    {users.map(user => (
                        <tr key={user.id}>
                            <td>{user.id}</td>
                            <td>{user.name}</td>
                            <td>{user.email}</td>
                            <td>{user.age}</td>
                            <td>
                                <button onClick={() => handleEdit(user)} className="edit">Edit</button>
                                <button onClick={() => handleDelete(user.id)} className="delete">Delete</button>
                            </td>
                        </tr>
                    ))}
                </tbody>
            </table>
        </div>
    );
}

export default App;
```

**File: C:\Users\Aalok kumar pandey\MyReactApp\reactapp\src\App.css**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f0f0f0;
}

.container {
    max-width: 800px;
    margin: 30px auto;
    padding: 20px;
    background: white;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

h1 {
    text-align: center;
    margin-bottom: 30px;
    color: #333;
}

.form {
    display: flex;
    gap: 10px;
    margin-bottom: 30px;
    flex-wrap: wrap;
}

.form input {
    flex: 1;
    min-width: 150px;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 14px;
}

.form button {
    padding: 10px 20px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
}

.form button:hover {
    background: #0056b3;
}

.table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

.table th, .table td {
    padding: 12px;
    text-align: left;
    border-bottom: 1px solid #ddd;
}

.table th {
    background: #f9f9f9;
    font-weight: bold;
}

.table tr:hover {
    background: #f5f5f5;
}

.edit, .delete {
    padding: 5px 10px;
    margin-right: 5px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
}

.edit {
    background: #28a745;
    color: white;
}

.edit:hover {
    background: #218838;
}

.delete {
    background: #dc3545;
    color: white;
}

.delete:hover {
    background: #c82333;
}
```

### Step 8: Run React App
Open terminal in reactapp folder:
```bash
npm run dev
```
Open: http://localhost:5173

---

## PART 5: GIT SETUP & VERSION CONTROL

### Step 9: Initialize Git Repository

Open terminal in main project folder (`C:\Users\Aalok kumar pandey\MyReactApp`):

```bash
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### Step 10: Create .gitignore File

**File: C:\Users\Aalok kumar pandey\MyReactApp\.gitignore**
```
node_modules/
.env
.vscode/
dist/
build/
*.log
.DS_Store
```

### Step 11: Git Workflow - Simple

#### Initial Commit
```bash
git add .
git commit -m "Initial commit: React + Node.js + MySQL setup"
```

#### Create Feature Branch
```bash
git checkout -b feature/crud-operations
```

#### Make Changes (Add/Edit Files)
```bash
git add .
git commit -m "Add CRUD functionality to React app"
```

#### Switch Back to Main
```bash
git checkout main
```

#### Merge Feature Branch
```bash
git merge feature/crud-operations
```

#### View Commit History
```bash
git log --oneline
```

#### View Current Status
```bash
git status
```

---

## PART 6: GITHUB SETUP (Optional)

### Step 12: Push to GitHub

1. Create repository on GitHub (https://github.com/new)
2. In VS Code terminal:

```bash
git remote add origin https://github.com/YOUR_USERNAME/MyReactApp.git
git branch -M main
git push -u origin main
```

### Step 13: Pull Request Workflow

1. Create new branch:
```bash
git checkout -b feature/new-feature
```

2. Make changes and commit:
```bash
git add .
git commit -m "Add new feature"
```

3. Push to GitHub:
```bash
git push origin feature/new-feature
```

4. On GitHub: Click "Compare & pull request" button
5. Create PR and merge after review

---

## PART 7: VIEWING DATA IN MySQL

### Option 1: MySQL Command Line
```sql
USE crud_app;
SELECT * FROM users;
```

### Option 2: MySQL Workbench
- Open MySQL Workbench
- Connect to your database
- Navigate to `crud_app` → `Tables` → `users`
- Right-click → "Select Rows - Limit 1000"

### Option 3: VS Code Terminal (Check Backend Logs)
When you make CRUD operations in React app, check terminal where backend is running:
```
GET /users → Returns all users
POST /users → Creates user
PUT /users/1 → Updates user with ID 1
DELETE /users/1 → Deletes user with ID 1
```

---

## QUICK COMMAND REFERENCE

### Backend
```bash
cd backend
npm start
```

### Frontend
```bash
cd reactapp
npm run dev
```

### Git Commands
```bash
git status              # Check current status
git add .               # Stage all changes
git commit -m "message" # Create commit
git checkout -b name    # Create new branch
git checkout name       # Switch branch
git merge name          # Merge branch
git log --oneline       # View history
git push                # Push to GitHub
git pull                # Pull from GitHub
```

---

## TROUBLESHOOTING

### Database Connection Error
- Check `.env` file has correct password
- Verify MySQL is running
- Verify database name is `crud_app`

### CORS Error in Console
- Backend server must be running on port 5000
- Check `cors()` is enabled in `server.js`

### Port Already in Use
```bash
# Windows - Find and kill process
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Can't See Data in MySQL
```sql
USE crud_app;
SELECT * FROM users;
DESCRIBE users;  -- See table structure
```

---

**That's it! Follow these steps in order and you'll have a complete CRUD application with Git version control.**
