<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Team HN RP</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 40px;
      background-image: url('cube.jpg');
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
      background-attachment: fixed;
      color: white;
      display: flex;
      justify-content: flex-start;
    }

    .top-right-image {
      position: fixed;
      top: 15px;
      right: 15px;
      width: 120px;
      height: auto;
      border-radius: 8px;
      box-shadow: 0 0 15px rgba(255, 0, 0, 0.7);
    }

    .container {
      display: grid;
      grid-template-columns: 350px 1fr 350px;
      gap: 40px;
      width: 100%;
      max-width: 1600px;
    }

    .left, .middle, .right {
      background: rgba(0, 0, 0, 0.6);
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.5);
    }

    /* Eingabefelder schwarz mit weißer Schrift */
    input[type="text"], textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 10px;
      border: 1px solid #555;
      border-radius: 4px;
      font-family: inherit;
      background-color: #000; /* schwarz */
      color: #fff;            /* weiß */
    }

    textarea {
      resize: vertical;
    }

    button {
      padding: 10px 15px;
      background-color: #3d013a;
      border: none;
      color: white;
      border-radius: 4px;
      cursor: pointer;
      margin-top: 10px;
    }

    ul {
      list-style-type: none;
      padding: 0;
      margin-top: 20px;
    }

    li {
      padding: 10px;
      border-bottom: 1px solid #eee;
      cursor: pointer;
      position: relative;
      transition: all 0.3s ease;
    }

    li:hover {
      background-color: rgba(255, 255, 255, 0.1);
      border-radius: 50px;
      box-shadow: 0 0 10px red, 0 0 20px red;
    }

    .info-display {
      white-space: pre-wrap;
      color: #fff;
      font-size: 1.1em;
      line-height: 1.5;
      background-color: rgba(255, 255, 255, 0.05);
      padding: 20px;
      border-radius: 8px;
      min-height: 200px;
    }

    /* Häckleind-Text immer schwarz */
    .heckleind-text {
      color: black;
      background: white;
      display: block;
      padding: 5px;
      border-radius: 4px;
      margin-top: 10px;
    }

    .delete-btn {
      background-color: #fd60fd;
      border: none;
      color: white;
      padding: 8px 15px;
      border-radius: 4px;
      cursor: pointer;
      margin-top: 15px;
      display: none;
    }

    .heckleind-btn {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background-color: red;
      color: white;
      padding: 12px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      border: none;
      box-shadow: 0 0 10px rgba(255,0,0,0.7);
    }
  </style>
</head>
<body>

  <img src="DE5F04A0-DA09-4338-8CE7-F00790FE25BB.jpeg" alt="Rose" class="top-right-image">

  <div class="container">
    <div class="left">
      <h2>Spieler hinzufügen</h2>
      <input type="text" id="idInput" placeholder="ID">
      <input type="text" id="todoInput" placeholder="Spieler">
      <textarea id="infoInput" placeholder="Informationen" rows="4"></textarea>
      <button onclick="addTodo()">Hinzufügen</button>

      <input type="text" id="searchInput" class="search" placeholder="Spieler suchen...">

      <ul id="todoList"></ul>
    </div>

    <div class="middle">
      <h2>Informationen</h2>
      <div id="infoDisplay" class="info-display">Wähle einen Spieler aus der Liste aus, um Informationen anzuzeigen.</div>
      <button id="deleteBtn" class="delete-btn" onclick="deleteSelected()">Löschen</button>
      <br>
      <select id="roleSelect" style="display:none; margin-top:10px;">
        <option value="">-- Rolle auswählen --</option>
        <option value="WebCoder">Web Coder</option>
        <option value="Inhaber">Inhaber</option>
        <option value="Stv.Inhaber">Stv.Inhaber</option>
        <option value="Assistent">Assistent</option>
        <option value="Owner">Owner</option>
        <option value="Owner Assistent">Owner Assistent</option>
        <option value="Projektleitung">Projektleitung</option>
        <option value="Stv.Projektleitung">Stv.Projektleitung</option>
        <option value="DC Techniker">DC Techniker</option>
        <option value="Management">Management</option>
        <option value="Teamleitung">Teamleitung</option>
        <option value="Stv.Teamleitung">Stv.Teamleitung</option>
        <option value="Administrator Leitung">Administrator Leitung</option>
        <option value="Super Administrator">Super Administrator</option>
        <option value="Administrator">Administrator</option>
        <option value="T. Administrator">T. Administrator</option>
        <option value="Moderator">Moderator</option>
        <option value="T.Moderator">T.Moderator</option>
        <option value="Eventleitung">Eventleitung</option>
        <option value="Supportleitung">Supportleitung</option>
        <option value="Head Supporter">Head Supporter</option>
        <option value="Supporter">Supporter</option>
        <option value="T Supporter">T Supporter</option>
        <option value="Partner">Partner</option>
      </select>
      <button id="addRoleBtn" class="role-btn" style="display:none;" onclick="addRole()">Rolle hinzufügen</button>
    </div>

    <div class="right">
      <h2>Mitglieder</h2>
      <ul id="overviewList"></ul>
    </div>
  </div>

  <!-- Häckleind Button -->
  <button class="heckleind-btn" onclick="addHeckleind()">Häckleind</button>

  <script>
    let selectedPlayer = null;

    window.onload = function () {
      const todos = JSON.parse(localStorage.getItem('todos')) || [];
      todos.forEach(todo => {
        addTodoToDOM(todo.id, todo.text, todo.info, todo.completed, todo.roles || [], todo.heckleind || "");
      });
    };

    function addTodo() {
      const idInput = document.getElementById('idInput');
      const input = document.getElementById('todoInput');
      const infoInput = document.getElementById('infoInput');
      const id = idInput.value.trim();
      const text = input.value.trim();
      const info = infoInput.value.trim();
      if (text === '') return;

      addTodoToDOM(id, text, info, false, [], "");
      idInput.value = '';
      input.value = '';
      infoInput.value = '';
      saveTodos();
    }

    function addTodoToDOM(id, text, info, completed, roles=[], heckleind="") {
      const li = document.createElement('li');
      li.setAttribute('data-id', id);
      li.setAttribute('data-text', text);
      li.setAttribute('data-info', info);
      li.setAttribute('data-roles', JSON.stringify(roles));
      li.setAttribute('data-heckleind', heckleind);
      if (completed) li.classList.add('completed');

      updateListItemDisplay(li);

      li.onclick = function () {
        const heck = li.getAttribute('data-heckleind') || "";
        document.getElementById('infoDisplay').innerHTML =
          `ID: ${id || "Keine"}<br>${info || "Keine Informationen verfügbar."}` +
          (heck ? `<div class="heckleind-text">Häckleind: ${heck}</div>` : "");
        document.getElementById('deleteBtn').style.display = 'inline-block';
        document.getElementById('roleSelect').style.display = 'inline-block';
        document.getElementById('addRoleBtn').style.display = 'inline-block';
        selectedPlayer = li;
      };

      document.getElementById('todoList').appendChild(li);
      updateOverview();
    }

    function updateListItemDisplay(li){
      const id = li.getAttribute('data-id');
      const text = li.getAttribute('data-text');
      const roles = JSON.parse(li.getAttribute('data-roles')) || [];

      li.innerHTML = (id ? `[${id}] ` : '') + text; 
      roles.forEach(r => {
        const span = document.createElement('div');
        span.className = 'role ' + r.replace(" ", "");
        span.textContent = r;

        const removeBtn = document.createElement('span');
        removeBtn.className = 'remove-role';
        removeBtn.textContent = "❌";
        removeBtn.onclick = (e) => {
          e.stopPropagation();
          removeRole(li, r);
        };

        span.appendChild(removeBtn);
        li.insertBefore(span, li.firstChild);
      });
    }

    function addRole(){
      if (!selectedPlayer) return;
      const role = document.getElementById('roleSelect').value;
      if (!role) return;

      let roles = JSON.parse(selectedPlayer.getAttribute('data-roles')) || [];
      if (!roles.includes(role)) roles.push(role);
      selectedPlayer.setAttribute('data-roles', JSON.stringify(roles));
      updateListItemDisplay(selectedPlayer);
      saveTodos();
      updateOverview();
    }

    function removeRole(li, role){
      let roles = JSON.parse(li.getAttribute('data-roles')) || [];
      roles = roles.filter(r => r !== role);
      li.setAttribute('data-roles', JSON.stringify(roles));
      updateListItemDisplay(li);
      saveTodos();
      updateOverview();
    }

    function deleteSelected() {
      if (selectedPlayer) {
        selectedPlayer.remove();
        document.getElementById('infoDisplay').textContent = "Wähle einen Spieler aus der Liste aus, um Informationen anzuzeigen.";
        document.getElementById('deleteBtn').style.display = 'none';
        document.getElementById('roleSelect').style.display = 'none';
        document.getElementById('addRoleBtn').style.display = 'none';
        selectedPlayer = null;
        saveTodos();
        updateOverview();
      }
    }

    function addHeckleind() {
      if (!selectedPlayer) return;
      const heck = prompt("Häckleind eintragen:");
      if (heck !== null) {
        selectedPlayer.setAttribute('data-heckleind', heck);
        const id = selectedPlayer.getAttribute('data-id');
        const info = selectedPlayer.getAttribute('data-info');
        document.getElementById('infoDisplay').innerHTML =
          `ID: ${id || "Keine"}<br>${info || "Keine Informationen verfügbar."}` +
          (heck ? `<div class="heckleind-text">Häckleind: ${heck}</div>` : "");
        saveTodos();
        updateOverview();
      }
    }

    function saveTodos() {
      const listItems = document.querySelectorAll('#todoList li');
      const todos = [];

      listItems.forEach(li => {
        const id = li.getAttribute('data-id');
        const text = li.getAttribute('data-text');
        const info = li.getAttribute('data-info') || "";
        const completed = li.classList.contains('completed');
        const roles = JSON.parse(li.getAttribute('data-roles')) || [];
        const heckleind = li.getAttribute('data-heckleind') || "";
        todos.push({ id, text, info, completed, roles, heckleind });
      });

      localStorage.setItem('todos', JSON.stringify(todos));
    }

    function updateOverview() {
      const overview = document.getElementById('overviewList');
      overview.innerHTML = '';
      const items = document.querySelectorAll('#todoList li');
      items.forEach(item => {
        const clone = item.cloneNode(true);
        clone.onclick = null;
        overview.appendChild(clone);
      });
    }

    document.getElementById('searchInput').addEventListener('input', function () {
      const query = this.value.toLowerCase();
      const items = document.querySelectorAll('#todoList li');

      items.forEach(item => {
        const name = item.getAttribute('data-text').toLowerCase();
        item.style.display = name.includes(query) ? '' : 'none';
      });
      updateOverview();
    });
  </script>

</body>
</html>
