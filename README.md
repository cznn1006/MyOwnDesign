<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Daily Journal</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: pink;
      margin: 0;
      padding: 20px;
      text-align: center;
    }
    h1 {
      margin-bottom: 20px;
    }
    .controls {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-bottom: 20px;
    }
    input, select, button {
      padding: 8px;
      font-size: 14px;
    }
    .board {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
      margin-top: 20px;
    }
    .column {
      background: #f1f1f1;
      padding: 15px;
      border-radius: 10px;
      text-align: left;
    }
    .column h2 {
      margin-bottom: 10px;
      font-size: 18px;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    li {
      background: #fff;
      padding: 8px;
      border-left: 4px solid gray;
      border-radius: 5px;
      margin-bottom: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    .low { border-color: purple; }
    .medium { border-color: purple; }
    .high { border-color: purple; }
  </style>
</head>
<body>

  <h1>My Daily Journal</h1>

  <div class="controls">
    <input type="text" id="taskInput" placeholder="New task...">
    <select id="priority">
      <option value="low">Low Priority</option>
      <option value="medium">Medium Priority</option>
      <option value="high">High Priority</option>
    </select>
    <button onclick="addActivity()">Add Activity</button>
  </div>

  <div class="controls">
    <input type="text" id="searchInput" placeholder="Search tasks..." onkeyup="renderTasks()">
    <button onclick="clearSearch()">Clear</button>
  </div>

  <div class="board">
    <div class="column">
      <h2>Morning Task</h2>
      <ul id="morningtask"></ul>
    </div>
    <div class="column">
      <h2>Afternoon List</h2>
      <ul id="afternoonlist"></ul>
    </div>
    <div class="column">
      <h2>Evening Notes</h2>
      <ul id="eveningnotes"></ul>
    </div>
  </div>

  <script>
    let tasks = [
      { text: "Check online mails", status: "morningtask", priority: "low" },
      { text: "Plan task for today", status: "morningtask", priority: "medium" },
      { text: "Prepare yourself", status: "morningtask", priority: "low" },
      { text: "Collaborate with team members", status: "afternoonlist", priority: "medium" },
      { text: "Gather Information", status: "afternoonlist", priority: "medium" },
      { text: "Review Assignment", status: "afternoonlist", priority: "medium" },
      { text: "Make deadlines of events", status: "eveningnotes", priority: "high" },
      { text: "Reflection/Gratitude", status: "eveningnotes", priority: "high" }
    ];

    function renderTasks() {
      const search = document.getElementById("searchInput").value.toLowerCase();
      ["morningtask", "afternoonlist", "eveningnotes"].forEach(col => {
        const ul = document.getElementById(col);
        ul.innerHTML = "";
        tasks.filter(task => task.status === col && task.text.toLowerCase().includes(search))
          .forEach(task => {
            const li = document.createElement("li");
            li.textContent = task.text;
            li.classList.add(task.priority);
            ul.appendChild(li);
          });
      });
    }

    function addActivity() {
      const input = document.getElementById("taskInput");
      const priority = document.getElementById("priority").value;
      if (input.value.trim() !== "") {
        tasks.push({ text: input.value, status: "morningtask", priority });
        input.value = "";
        renderTasks();
      }
    }

    function clearSearch() {
      document.getElementById("searchInput").value = "";
      renderTasks();
    }

    renderTasks();
  </script>

</body>
</html>
