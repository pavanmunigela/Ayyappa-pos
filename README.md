# Ayyappa-pos

<!DOCTYPE html>
<html lang="te">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AYYAPPA ICE CREAM & DAIRY</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
body {
  font-family: Arial, sans-serif;
  background: #f1f5f9;
  margin: 0;
  padding: 25px;
}
.box {
  max-width: 380px;
  margin: 60px auto;
  padding: 25px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 3px 15px #ccc;
  text-align: center;
}
input, button {
  width: 100%;
  box-sizing: border-box;
  padding: 13px;
  margin: 10px 0;
  border-radius: 8px;
  font-size: 16px;
}
input { border: 1px solid #ccc; }
button {
  background: #146c43;
  color: white;
  border: 0;
}
#message { color: #c00; }
</style>
</head>
<body>

<div class="box" id="login">
<h2>AYYAPPA</h2>
<h3>ICE CREAM & DAIRY</h3>
<p>Admin / Staff Login</p>
<input id="email" type="email" placeholder="Email">
<input id="password" type="password" placeholder="Password">
<button onclick="loginUser()">LOGIN</button>
<p id="message"></p>
</div>

<div class="box" id="dashboard" style="display:none">
<h2>AYYAPPA POS</h2>
<h3 id="welcome"></h3>
<p id="role"></p>
<div id="adminMenu" style="display:none">
<p>Admin Dashboard</p>
<p>Products | Purchases | Expenses | Reports</p>
</div>
<div id="staffMenu" style="display:none">
<p>Staff Dashboard</p>
<p>Billing | Sales | Products</p>
</div>
<button onclick="logoutUser()">LOGOUT</button>
</div>

<script>
const SUPABASE_URL =
'https://kxcqhraqgpwcsdzejmxc.supabase.co';

const SUPABASE_KEY =
'sb_publishable_o6c-Fds-Q6OcL1e8e3jUhA_H2Zhd_VI';

const db = window.supabase.createClient(
  SUPABASE_URL, SUPABASE_KEY
);

async function loginUser() {
  const email = document.getElementById('email').value.trim();
  const password = document.getElementById('password').value;
  const msg = document.getElementById('message');

  msg.textContent = 'Please wait...';

  const { data, error } = await db.auth.signInWithPassword({
    email, password
  });

  if (error) {
    msg.textContent = error.message;
    return;
  }

  const { data: role, error: roleError } =
    await db.rpc('get_my_role');

  if (roleError || !['admin', 'staff'].includes(role)) {
    await db.auth.signOut();
    msg.textContent = 'Role verification failed.';
    return;
  }

  document.getElementById('login').style.display = 'none';
  document.getElementById('dashboard').style.display = 'block';
  document.getElementById('welcome').textContent = email;
  document.getElementById('role').textContent =
    'Role: ' + role.toUpperCase();

  document.getElementById(
    role === 'admin' ? 'adminMenu' : 'staffMenu'
  ).style.display = 'block';
}

async function logoutUser() {
  await db.auth.signOut();
  location.reload();
}
</script>
</body>
</html>
