# Practical-11
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML5 APIs Demo</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
        }

        #dragBox {
            width: 100px;
            height: 100px;
            background-color: skyblue;
            margin: 20px auto;
            cursor: grab;
        }

        #dropArea {
            width: 200px;
            height: 200px;
            border: 2px dashed black;
            margin: 20px auto;
            line-height: 200px;
        }

        button {
            padding: 10px 15px;
            margin: 10px;
        }
    </style>
</head>
<body>

    <h1>HTML5 APIs Demo</h1>

    
    <h2>Drag & Drop</h2>
    <div id="dragBox" draggable="true">Drag me</div>
    <div id="dropArea">Drop here</div>

    <!-- Geolocation Section -->
    <h2>Geolocation</h2>
    <button onclick="getLocation()">Get Location</button>
    <p id="location"></p>

    <!-- Web Storage Section -->
    <h2>Web Storage (Local Storage)</h2>
    <input type="text" id="nameInput" placeholder="Enter your name">
    <br>
    <button onclick="saveData()">Save</button>
    <button onclick="loadData()">Load</button>
    <p id="output"></p>

<script>
    // Drag & Drop
    const dragBox = document.getElementById("dragBox");
    const dropArea = document.getElementById("dropArea");

    dragBox.addEventListener("dragstart", function(event) {
        event.dataTransfer.setData("text", event.target.id);
    });

    dropArea.addEventListener("dragover", function(event) {
        event.preventDefault();
    });

    dropArea.addEventListener("drop", function(event) {
        event.preventDefault();
        const data = event.dataTransfer.getData("text");
        event.target.appendChild(document.getElementById(data));
        dropArea.innerHTML = "";
    });

    
    function getLocation() {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(showPosition);
        } else {
            document.getElementById("location").innerText = "Geolocation not supported.";
        }
    }

    function showPosition(position) {
        document.getElementById("location").innerText =
            "Latitude: " + position.coords.latitude +
            " , Longitude: " + position.coords.longitude;
    }

    // Web Storage
    function saveData() {
        const name = document.getElementById("nameInput").value;
        localStorage.setItem("username", name);
        alert("Data Saved!");
    }

    function loadData() {
        const name = localStorage.getItem("username");
        document.getElementById("output").innerText = "Stored Name: " + name;
    }
</script>

</body>
</html>
