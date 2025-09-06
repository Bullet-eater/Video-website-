<div class="login-box">
    <h2>Login</h2>
    <?php if (isset($error)) echo "<p style='color:red'>$error</p>"; ?>
    <form method="POST">
        <input type="email" name="email" placeholder="Email" required>
        <input type="password" name="password" placeholder="Password" required>
        <button type="submit" name="login">Login</button>
    </form>
</div>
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

