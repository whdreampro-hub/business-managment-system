# Business Management System

This repository demonstrates a **single-user business management system**. One primary administrator owns the workspace and controls access. Other people may use the system only after the administrator explicitly grants them permission.

The project is intended as a learning reference for developers building small business tools with an owner-controlled access model.

> **Security warning — educational examples only.** The PHP snippets below are intentionally simplified and are not safe to deploy unchanged. The signup example builds SQL from request values, HTML messages are echoed without consistent output escaping, and the first-account-only check can race if two signup requests arrive at once. The dashboard example also prints the session username directly. Before adapting these examples for a real application:
>
> - Use prepared statements for every database query that includes request or session data.
> - Escape all dynamic HTML with `htmlspecialchars(..., ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`.
> - Enforce authentication and administrator authorization on every protected server-side route.
> - Add CSRF protection, login rate limiting, secure session-cookie settings, and session ID regeneration after login.
> - Create the initial administrator through a controlled setup step, then disable public registration; enforce the single-admin rule with database constraints or a transaction.
> - Load database credentials from the server environment, not committed PHP files.
>
> Treat the code as a teaching sketch, not a production-ready application.

## Access model

- The first account is the primary administrator.
- Public registration should be closed after the administrator account has been created.
- The administrator is responsible for granting and revoking any additional access.
- Every protected page must verify the authenticated session on the server; hiding links in the interface is not sufficient.

## Example implementation

The PHP examples below illustrate a basic session-protected dashboard and a first-account-only signup flow. Adapt table names, database configuration, and authorization rules to your own application before using them.

## PHP example: protected dashboard

### `dashboard.php`
   <?php
session_start();
include "connect.php";

if(!isset($_SESSION['user'])){
    header("Location: login.php");
    exit();
}

/* STATS */
$employees = mysqli_fetch_assoc(mysqli_query($conn,"SELECT COUNT(*) total FROM employees"))['total'];
$paid = mysqli_fetch_assoc(mysqli_query($conn,"SELECT COUNT(*) total FROM employees WHERE payment_status='paid'"))['total'];
$unpaid = mysqli_fetch_assoc(mysqli_query($conn,"SELECT COUNT(*) total FROM employees WHERE payment_status='unpaid'"))['total'];
$expenses = mysqli_fetch_assoc(mysqli_query($conn,"SELECT SUM(amount) total FROM used_today"))['total'];
?>

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Dashboard</title>
<link rel="stylesheet" href="style.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>

<div class="sidebar">
  <h2>Business</h2>
  <a class="active" href="dashboard.php"><i class="fas fa-home"></i> Dashboard</a>
  <a href="employees.php"><i class="fas fa-users"></i> Employees</a>
  <a href="used_today.php"><i class="fas fa-money-bill"></i> Expenses</a>
  <a href="saving.php"><i class="fas fa-piggy-bank"></i> Saving</a>
  <a href="logout.php"><i class="fas fa-sign-out-alt"></i> Logout</a>
</div>

<div class="content">

<div class="header">
  <h1>📊 Dashboard</h1>
  <span>Welcome, <?php echo $_SESSION['user']; ?></span>
</div>

<div class="stats">

  <div class="card">
    <h3>Employees</h3>
    <p><?php echo $employees; ?></p>
  </div>

  <div class="card green">
    <h3>Paid</h3>
    <p><?php echo $paid; ?></p>
  </div>

  <div class="card red">
    <h3>Unpaid</h3>
    <p><?php echo $unpaid; ?></p>
  </div>

  <div class="card blue">
    <h3>Total Expenses</h3>
    <p>FRW <?php echo number_format($expenses,2); ?></p>
  </div>

</div>

<div class="card">
<h3>Quick Actions</h3>
<div class="quick-links">
  <a href="employees.php">➕ Add Employee</a>
  <a href="used_today.php">💸 Add Expense</a>
  <a href="saving.php">🏦 View Savings</a>
</div>
</div>

</div>

</body>
</html>


/* AND ONTHER IMPORTANCE CODE YOU CAN TRY IS SIGHNUP THE LOGIC OF SINGLE USER SYSTEM */

### `signup.php` — create the initial administrator 

   <?php
include "connect.php";
session_start();

$error = "";
$success = "";

if(isset($_POST['signup'])){
    // Check if a user already exists
    $userCount = mysqli_fetch_assoc(mysqli_query($conn, "SELECT COUNT(*) as count FROM users"))['count'];

    if($userCount > 0){
        $error = "Umukoresha umwe gusa wemerewe. Injira ukoresheje konti isanzwe.";
    } else {
        $username = mysqli_real_escape_string($conn, $_POST['username']);
        $email = mysqli_real_escape_string($conn, $_POST['email']);
        $password = password_hash($_POST['password'], PASSWORD_DEFAULT);

        $sql = "INSERT INTO users(username, email, password) VALUES('$username', '$email', '$password')";
        if(mysqli_query($conn, $sql)){
            $success = "Konti yakozwe neza! Injira hano.";
            header("refresh:2;url=login.php");
        } else {
            $error = "Habaye ikibazo, ongera ugerageze.";
        }
    }
}
?>
<!DOCTYPE html>
<html lang="rw">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Account</title>
    <style>
        body { font-family: Arial; background: #f8fafc; display:flex; justify-content:center; align-items:center; height:100vh; margin:0; }
        .box { background:#fff; padding:30px; border-radius:15px; width:350px; box-shadow:0 5px 20px rgba(0,0,0,0.1); text-align:center;}
        input { width:100%; padding:12px; margin:10px 0; border-radius:8px; border:1px solid #ccc; }
        button { padding:12px; width:100%; background:#3b82f6; color:#fff; border:none; border-radius:8px; cursor:pointer; }
        .error { background:#fee2e2; color:#b91c1c; padding:10px; border-radius:8px; margin-bottom:10px; }
        .success { background:#dcfce7; color:#15803d; padding:10px; border-radius:8px; margin-bottom:10px; }
        a { color:#3b82f6; text-decoration:none; }
    </style>
</head>
<body>
    <div class="box">
        <h2>Create Account</h2>

        <?php if($error) echo "<div class='error'>$error</div>"; ?>
        <?php if($success) echo "<div class='success'>$success</div>"; ?>

        <form method="POST">
            <input type="text" name="username" placeholder="Username" required>
            <input type="email" name="email" placeholder="Email" required>
            <input type="password" name="password" placeholder="Password" required>
            <button type="submit" name="signup">Sign Up</button>
        </form>
        <p>Already have an account? <a href="login.php">Login</a></p>
    </div>
</body>
</html>


