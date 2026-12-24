
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>AfriTrade SeaTrack | Admin Login</title>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #082b45, #087e83);
    }

    .container {
      width: 100%;
      max-width: 420px;
      background: white;
      padding: 35px;
      border-radius: 18px;
      box-shadow: 0 15px 45px rgba(0,0,0,.25);
    }

    .logo {
      text-align: center;
      font-size: 38px;
      margin-bottom: 10px;
    }

    h1 {
      text-align: center;
      color: #083b55;
      font-size: 25px;
      margin-bottom: 8px;
    }

    .subtitle {
      text-align: center;
      color: #718096;
      font-size: 14px;
      margin-bottom: 30px;
    }

    label {
      display: block;
      margin: 18px 0 8px;
      color: #243b53;
      font-weight: bold;
      font-size: 14px;
    }

    input {
      width: 100%;
      padding: 14px;
      border: 1px solid #ccd5dd;
      border-radius: 8px;
      font-size: 16px;
    }

    input:focus {
      outline: 2px solid #087e83;
      border-color: #087e83;
    }

    button {
      width: 100%;
      padding: 15px;
      margin-top: 25px;
      border: none;
      border-radius: 8px;
      background: #087e83;
      color: white;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    button:disabled {
      opacity: .6;
    }

    #message {
      margin-top: 18px;
      text-align: center;
      font-size: 14px;
      line-height: 1.5;
    }

    .footer {
      text-align: center;
      margin-top: 25px;
      color: #718096;
      font-size: 12px;
    }
  </style>
</head>

<body>

  <main class="container">

    <div class="logo">🚢</div>

    <h1>AfriTrade SeaTrack</h1>

    <p class="subtitle">
      Secure Shipment Management Portal
    </p>

    <form id="loginForm">

      <label for="email">Administrator Email</label>
      <input
        type="email"
        id="email"
        placeholder="Enter your registered email"
        autocomplete="username"
        required
      >

      <label for="password">Password</label>
      <input
        type="password"
        id="password"
        placeholder="Enter your password"
        autocomplete="current-password"
        required
      >

      <button id="loginButton" type="submit">
        Administrator Login
      </button>

    </form>

    <p id="message" role="status" aria-live="polite"></p>

    <div class="footer">
      AfriTrade SeaTrack © 2026<br>
      Shipment Tracking & Management
    </div>

  </main>

  <script>
    // STEP 1: Insert your Supabase project details here.
    const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
    const SUPABASE_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";

    const message = document.getElementById("message");
    const button = document.getElementById("loginButton");

    const configured =
      SUPABASE_URL.startsWith("https://") &&
      !SUPABASE_URL.includes("YOUR_") &&
      !SUPABASE_KEY.includes("YOUR_");

    let supabaseClient = null;

    if (configured && window.supabase) {
      supabaseClient = window.supabase.createClient(
        SUPABASE_URL,
        SUPABASE_KEY
      );
    }

    document.getElementById("loginForm")
      .addEventListener("submit", async function(event) {

        event.preventDefault();

        if (!supabaseClient) {
          message.style.color = "#b42318";
          message.textContent =
            "Supabase connection is not configured yet.";
          return;
        }

        button.disabled = true;
        button.textContent = "Signing in...";
        message.textContent = "";

        try {
          const email =
            document.getElementById("email").value.trim();

          const password =
            document.getElementById("password").value;

          const { data, error } =
            await supabaseClient.auth.signInWithPassword({
              email,
              password
            });

          if (error) throw error;

          const { data: profile, error: profileError } =
            await supabaseClient
              .from("profiles")
              .select("role")
              .eq("id", data.user.id)
              .single();

          if (profileError) throw profileError;

          if (profile.role !== "admin") {
            await supabaseClient.auth.signOut();
            throw new Error(
              "Administrator access only. Contact your administrator."
            );
          }

          message.style.color = "#087e83";
          message.textContent =
            "Login successful. Administrator verified.";

          window.location.href = "dashboard.html";

        } catch (error) {
          message.style.color = "#b42318";
          message.textContent = error.message;
        } finally {
          button.disabled = false;
          button.textContent = "Administrator Login";
        }
      });
  </script>

</body>
</html>
