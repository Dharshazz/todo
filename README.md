# Ex03 To-Do List using JavaScript
## Date: 08.08.2026

## AIM
To create a To-do Application with all features using JavaScript.

## ALGORITHM
### STEP 1
Build the HTML structure (index.html).

### STEP 2
Style the App (style.css).

### STEP 3
Plan the features the To-Do App should have.

### STEP 4
Create a To-do application using Javascript.

### STEP 5
Add functionalities.

### STEP 6
Test the App.

### STEP 7
Open the HTML file in a browser to check layout and functionality.

### STEP 8
Fix styling issues and refine content placement.

### STEP 9
Deploy the website.

### STEP 10
Upload to GitHub Pages for free hosting.

## PROGRAM
script.js
```
// Get tasks from Local Storage
let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

let currentFilter = "all";

// Add Task
function addTask() {

    const input = document.getElementById("taskInput");
    const taskText = input.value.trim();

    if (taskText === "") {
        alert("Please enter a task!");
        return;
    }

    const task = {
        id: Date.now(),
        text: taskText,
        completed: false
    };

    tasks.push(task);

    saveTasks();

    input.value = "";

    displayTasks();
}

// Display Tasks
function displayTasks() {

    const taskList = document.getElementById("taskList");
    const searchText =
        document.getElementById("searchInput").value.toLowerCase();

    taskList.innerHTML = "";

    let filteredTasks = tasks.filter(function(task) {

        const matchesSearch =
            task.text.toLowerCase().includes(searchText);

        if (currentFilter === "active") {
            return !task.completed && matchesSearch;
        }

        if (currentFilter === "completed") {
            return task.completed && matchesSearch;
        }

        return matchesSearch;
    });

    if (filteredTasks.length === 0) {

        taskList.innerHTML =
            '<li class="empty">No tasks found.</li>';

    } else {

        filteredTasks.forEach(function(task) {

            const li = document.createElement("li");

            li.className =
                task.completed ? "task completed" : "task";

            li.innerHTML = `
                <div class="task-left">

                    <input
                        type="checkbox"
                        ${task.completed ? "checked" : ""}
                        onchange="toggleTask(${task.id})"
                    >

                    <span class="task-text">
                        ${escapeHTML(task.text)}
                    </span>

                </div>

                <div class="actions">

                    <button
                        class="edit-btn"
                        onclick="editTask(${task.id})">
                        Edit
                    </button>

                    <button
                        class="delete-btn"
                        onclick="deleteTask(${task.id})">
                        Delete
                    </button>

                </div>
            `;

            taskList.appendChild(li);
        });
    }

    updateStats();
}

// Toggle Complete
function toggleTask(id) {

    tasks = tasks.map(function(task) {

        if (task.id === id) {
            task.completed = !task.completed;
        }

        return task;
    });

    saveTasks();
    displayTasks();
}

// Edit Task
function editTask(id) {

    const task = tasks.find(function(task) {
        return task.id === id;
    });

    const newText = prompt("Edit your task:", task.text);

    if (newText !== null && newText.trim() !== "") {

        task.text = newText.trim();

        saveTasks();
        displayTasks();
    }
}

// Delete Task
function deleteTask(id) {

    const confirmDelete =
        confirm("Are you sure you want to delete this task?");

    if (confirmDelete) {

        tasks = tasks.filter(function(task) {
            return task.id !== id;
        });

        saveTasks();
        displayTasks();
    }
}

// Filter Tasks
function setFilter(filter, button) {

    currentFilter = filter;

    document.querySelectorAll(".filter-btn").forEach(function(btn) {
        btn.classList.remove("active");
    });

    button.classList.add("active");

    displayTasks();
}

// Clear Completed
function clearCompleted() {

    tasks = tasks.filter(function(task) {
        return !task.completed;
    });

    saveTasks();
    displayTasks();
}

// Update Statistics
function updateStats() {

    const total = tasks.length;

    const completed =
        tasks.filter(function(task) {
            return task.completed;
        }).length;

    const active = total - completed;

    document.getElementById("totalCount").textContent = total;

    document.getElementById("activeCount").textContent = active;

    document.getElementById("completedCount").textContent = completed;
}

// Save Tasks
function saveTasks() {

    localStorage.setItem("tasks", JSON.stringify(tasks));
}

// Prevent HTML injection
function escapeHTML(text) {

    const div = document.createElement("div");

    div.textContent = text;

    return div.innerHTML;
}

// Enter key adds task
document.getElementById("taskInput").addEventListener(
    "keypress",
    function(event) {

        if (event.key === "Enter") {
            addTask();
        }
    }
);

// Initial Display
displayTasks();
```
simple.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Todo Application</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="container">

        <h1>📝 My Todo List</h1>
        <p class="subtitle">Organize your tasks and stay productive</p>

        <!-- Add Task -->
        <div class="input-section">
            <input
                type="text"
                id="taskInput"
                placeholder="Enter a new task..."
            >
            <button id="addBtn" onclick="addTask()">Add Task</button>
        </div>

        <!-- Search -->
        <div class="search-section">
            <input
                type="text"
                id="searchInput"
                placeholder="🔍 Search tasks..."
                onkeyup="displayTasks()"
            >
        </div>

        <!-- Filters -->
        <div class="filters">
            <button class="filter-btn active" onclick="setFilter('all', this)">
                All
            </button>

            <button class="filter-btn" onclick="setFilter('active', this)">
                Active
            </button>

            <button class="filter-btn" onclick="setFilter('completed', this)">
                Completed
            </button>
        </div>

        <!-- Task Statistics -->
        <div class="stats">
            <span>Total: <strong id="totalCount">0</strong></span>
            <span>Active: <strong id="activeCount">0</strong></span>
            <span>Completed: <strong id="completedCount">0</strong></span>
        </div>

        <!-- Task List -->
        <ul id="taskList"></ul>

        <!-- Clear Completed -->
        <button class="clear-btn" onclick="clearCompleted()">
            Clear Completed
        </button>

    </div>

    <!-- Footer -->
    <footer>
        <p>© 2026 Todo Application</p>
        <p><strong>Name:</strong> THARSHAN R</p>
        <p><strong>Register Number:</strong> 212223223004</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
```
style.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    min-height: 100vh;
    background: linear-gradient(135deg, #dbeafe, #ede9fe);
    color: #333;
}

/* Main Container */
.container {
    width: 90%;
    max-width: 750px;
    margin: 50px auto;
    padding: 30px;
    background: white;
    border-radius: 15px;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

/* Heading */
h1 {
    text-align: center;
    color: #2563eb;
    margin-bottom: 8px;
}

.subtitle {
    text-align: center;
    color: #666;
    margin-bottom: 25px;
}

/* Add Task */
.input-section {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;
}

.input-section input {
    flex: 1;
    padding: 13px;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 16px;
}

button {
    border: none;
    cursor: pointer;
    border-radius: 7px;
    font-size: 14px;
}

#addBtn {
    padding: 13px 20px;
    background: #2563eb;
    color: white;
}

#addBtn:hover {
    background: #1d4ed8;
}

/* Search */
.search-section {
    margin-bottom: 15px;
}

.search-section input {
    width: 100%;
    padding: 13px;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 15px;
}

/* Filters */
.filters {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin: 20px 0;
}

.filter-btn {
    padding: 9px 18px;
    background: #e5e7eb;
    color: #333;
}

.filter-btn:hover,
.filter-btn.active {
    background: #2563eb;
    color: white;
}

/* Statistics */
.stats {
    display: flex;
    justify-content: space-around;
    padding: 15px;
    margin-bottom: 15px;
    background: #f3f4f6;
    border-radius: 8px;
}

/* Task List */
#taskList {
    list-style: none;
}

.task {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 14px;
    margin-bottom: 10px;
    background: #f8fafc;
    border-left: 5px solid #2563eb;
    border-radius: 7px;
}

.task-left {
    display: flex;
    align-items: center;
    gap: 10px;
    flex: 1;
}

.task-left span {
    word-break: break-word;
}

.task.completed {
    border-left-color: #16a34a;
}

.task.completed .task-text {
    text-decoration: line-through;
    color: #888;
}

/* Action Buttons */
.actions {
    display: flex;
    gap: 5px;
}

.edit-btn {
    background: #f59e0b;
    color: white;
    padding: 7px 10px;
}

.delete-btn {
    background: #dc2626;
    color: white;
    padding: 7px 10px;
}

.edit-btn:hover {
    background: #d97706;
}

.delete-btn:hover {
    background: #b91c1c;
}

/* Empty Message */
.empty {
    text-align: center;
    color: #888;
    padding: 25px;
}

/* Clear Button */
.clear-btn {
    display: block;
    margin: 20px auto 0;
    padding: 10px 20px;
    background: #ef4444;
    color: white;
}

.clear-btn:hover {
    background: #dc2626;
}

/* Footer */
footer {
    text-align: center;
    padding: 25px;
    background: #172554;
    color: white;
    margin-top: 30px;
}

footer p {
    margin: 5px;
}

/* Responsive Design */
@media (max-width: 600px) {

    .container {
        width: 95%;
        padding: 20px;
        margin: 20px auto;
    }

    .input-section {
        flex-direction: column;
    }

    #addBtn {
        width: 100%;
    }

    .filters {
        flex-wrap: wrap;
    }

    .stats {
        flex-direction: column;
        gap: 8px;
        text-align: center;
    }

    .task {
        align-items: flex-start;
        flex-direction: column;
    }

    .actions {
        width: 100%;
    }

    .actions button {
        flex: 1;
    }
}
```

## OUTPUT
![alt text](image.png)

## RESULT
The program for creating To-do list using JavaScript is executed successfully.
