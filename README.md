# To-Do-List
✅ To-Do List Application (HTML, CSS, JavaScript)

This is a simple and interactive To-Do List Web Application built using HTML, CSS, and JavaScript with Local Storage support. It allows users to add, delete, and mark tasks as completed. Tasks are stored in the browser using Local Storage, so they remain available even after refreshing or closing the page.

🎯 Project Features

➕ Add new tasks

✅ Mark tasks as completed

❌ Delete tasks

💾 Saves tasks in browser using Local Storage

🔄 Auto reloads saved tasks on page refresh

✨ Clean and simple user interface

📁 Folder Structure
/to-do-list
│
├── index.html      # Main HTML file
└── README.md       # Project documentation

⚙️ Technologies Used
Technology	Purpose
HTML	Page structure
CSS	Styling and layout
JavaScript	App functionality
LocalStorage	Data saving in browser
🚀 How It Works
1. Add Task

When the user enters a task and clicks Add, the task is:

Displayed in the task list

Stored in Local Storage as an object ({text: "task", completed: false})

2. Mark Task Completed

When clicking a task, its completed status toggles:

The task gets a line-through style

Completed status is updated in Local Storage

3. Delete Task

The delete button removes the task:

Task is removed from list

Updated in Local Storage

4. Local Storage

All tasks are saved in the browser using:

localStorage.setItem("tasks", JSON.stringify(tasks));


and retrieved on page load using:

JSON.parse(localStorage.getItem("tasks"));

🧠 Code Explanation
✅ HTML Overview

Provides the structure for input field, add button, and task list.

A simple layout using a centered container.

🎨 CSS Overview

Styled layout with modern UI

Hover effects for button and delete action

Strike-through effect for completed tasks

⚡ JavaScript Overview

The script contains:

Function Name	Purpose
addTask()	Adds a new task into Local Storage
loadTasks()	Loads saved tasks from Local Storage
toggleTask()	Marks a task as completed
deleteTask()	Deletes a task from the list

📦 How to Run

Download the project folder

Open the project folder

Double-click index.html to open in browser

Start adding your tasks ✅

🌟 Future Enhancements (Optional)

Add Edit Task option

Add Task Due Date

Add Categories or Priority

Add Search Tasks

Create Dark Mode

Backend storage using Node.js or Firebase

🙌 Contributing

Contributions are welcome! Feel free to fork this repository and create a pull request.

📜 License

This project is open-source and free to use.
