<?php
session_start();

// Hardcoded users (emails + password)
$users = [
    "charles@gmail.com" => "Hell",
    "weaver@gmail.com" => "Hell",
    "talking@gmail.com" => "Hell"
];

// Handle login
if (isset($_POST["login"])) {
    $email = $_POST["email"];
    $password = $_POST["password"];

    if (isset($users[$email]) && $users[$email] === $password) {
        $_SESSION["user"] = $email;
        header("Location: ?page=feed");
        exit();
    } else {
        $error = "❌ Invalid email or password";
    }
}

// Handle logout
if (isset($_GET["logout"])) {
    session_destroy();
    header("Location: ?page=login");
    exit();
}

// Current page
$page = isset($_GET["page"]) ? $_GET["page"] : "login";
?>
<!DOCTYPE html>
<html>
<head>
    <title>Mini TikTok Clone</title>
    <style>
        body { font-family: Arial, sans-serif; margin:0; background:#111; color:#fff; }
        .login-box { max-width:300px; margin:100px auto; padding:20px; background:#222; border-radius:10px; }
        input { width:100%; padding:10px; margin:5px 0; border:none; border-radius:5px; }
        button { width:100%; padding:10px; background:#ff0050; border:none; border-radius:5px; color:white; cursor:pointer; }
        .feed { display:flex; flex-direction:column; align-items:center; }
        .video { margin:20px; }
        video { width:300px; height:500px; border-radius:15px; }
        a { color:#ff0050; text-decoration:none; }
    </style>
</head>
<body>

<?php if ($page == "login"): ?>
    <div class="login-box">
        <h2>Login</h2>
        <?php if (isset($error)) echo "<p style='color:red'>$error</p>"; ?>
        <form method="POST">
            <input type="email" name="email" placeholder="Email" required>
            <input type="password" name="password" placeholder="Password" required>
            <button type="submit" name="login">Login</button>
        </form>
    </div>

<?php elseif ($page == "feed" && isset($_SESSION["user"])): ?>
    <div class="feed">
        <h2>Welcome <?= $_SESSION["user"] ?> 🎬</h2>
        <p><a href="?logout=1">Logout</a></p>

        <div class="video">
            <video src="sample1.mp4" controls loop></video>
        </div>
        <div class="video">
            <video src="sample2.mp4" controls loop></video>
        </div>
        <div class="video">
            <video src="sample3.mp4" controls loop></video>
        </div>
        <p>📌 Replace sample1.mp4, sample2.mp4, sample3.mp4 with your own videos.</p>
    </div>

<?php else: ?>
    <p style="text-align:center; margin-top:100px;">⚠️ Please <a href="?page=login">login</a> first.</p>
<?php endif; ?>

</body>
</html>
