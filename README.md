<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quản Lý & Chúc Mừng Sinh Nhật</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f7f7f7;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 600px;
            background: white;
            margin: auto;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        input, button {
            width: 100%;
            padding: 10px;
            margin-top: 8px;
        }
        button { cursor: pointer; }
        table {
            width: 100%;
            margin-top: 15px;
            border-collapse: collapse;
        }
        table, th, td {
            border: 1px solid #ddd;
            padding: 10px;
        }
        th { background: #f0f0f0; }
    </style>
</head>
<body>

<div class="container">
    <h2>🎂 Quản Lý & Chúc Mừng Sinh Nhật</h2>

    <h3>➕ Thêm người mới</h3>
    <input type="text" id="name" placeholder="Nhập tên...">
    <input type="date" id="birthday">
    <input type="email" id="email" placeholder="Nhập email (để nhận lời chúc)">
    <button onclick="addPerson()">Thêm vào danh sách</button>

    <h3>📃 Danh sách người dùng</h3>
    <table id="userTable">
        <tr>
            <th>Tên</th>
            <th>Sinh nhật</th>
            <th>Tuổi</th>
            <th>Ngày còn lại</th>
        </tr>
    </table>

    <h3>🎉 Sinh nhật hôm nay</h3>
    <div id="todayBirthday" style="padding:10px; background:#fff3c4; display:none;"></div>

    <h3>📁 Tải danh sách sinh nhật lên</h3>
    <input type="file" id="fileUpload" accept=".json" onchange="uploadFile()">

    <h3>📥 Tải danh sách xuống</h3>
    <button onclick="downloadList()">Tải danh sách (.json)</button>
</div>

<script>
let users = JSON.parse(localStorage.getItem("users") || "[]");
refreshTable();

// Thêm người
function addPerson() {
    let name = document.getElementById("name").value;
    let birthday = document.getElementById("birthday").value;
    let email = document.getElementById("email").value;

    if (!name || !birthday) return alert("Vui lòng nhập đủ thông tin!");

    users.push({ name, birthday, email });
    localStorage.setItem("users", JSON.stringify(users));

    refreshTable();
}

// Cập nhật bảng
function refreshTable() {
    const table = document.getElementById("userTable");
    table.innerHTML = `
        <tr>
            <th>Tên</th>
            <th>Sinh nhật</th>
            <th>Tuổi</th>
            <th>Ngày còn lại</th>
        </tr>
    `;

    const today = new Date();
    const birthdayTodayList = [];

    users.forEach(user => {
        const birth = new Date(user.birthday);
        const todayYear = today.getFullYear();

        let age = todayYear - birth.getFullYear();
        const nextBDay = new Date(todayYear, birth.getMonth(), birth.getDate());

        if (today < nextBDay) age--;
        if (today > nextBDay) nextBDay.setFullYear(todayYear + 1);

        const daysLeft = Math.ceil((nextBDay - today) / (1000 * 60 * 60 * 24));

        // Nếu hôm nay sinh nhật
        if (daysLeft === 0) birthdayTodayList.push(user);

        table.innerHTML += `
            <tr>
                <td>${user.name}</td>
                <td>${user.birthday}</td>
                <td>${age}</td>
                <td>${daysLeft} ngày</td>
            </tr>
        `;
    });

    // Hiển thị sinh nhật hôm nay
    const todayDiv = document.getElementById("todayBirthday");
    if (birthdayTodayList.length > 0) {
        todayDiv.style.display = "block";
        todayDiv.innerHTML = birthdayTodayList
            .map(u => `🎉 Hôm nay là sinh nhật của <b>${u.name}</b>!<br>`)
            .join("");
    } else {
        todayDiv.style.display = "none";
    }
}

// Tải danh sách xuống
function downloadList() {
    const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(users));
    const link = document.createElement('a');
    link.href = dataStr;
    link.download = "birthday_list.json";
    link.click();
}

// Upload danh sách người khác
function uploadFile() {
    const file = document.getElementById("fileUpload").files[0];
    const reader = new FileReader();

    reader.onload = function() {
        const imported = JSON.parse(reader.result);
        users = users.concat(imported);
        localStorage.setItem("users", JSON.stringify(users));
        refreshTable();
    };

    reader.readAsText(file);
}
</script>

</body>
</html>
