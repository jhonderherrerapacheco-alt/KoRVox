# KoRVox
Roblox To a KoRVox
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Korbox Login</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #1f2023, #2b2d31);
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .login-container {
            background-color: #393b3d;
            padding: 30px;
            border-radius: 12px;
            width: 340px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.4);
            text-align: center;
        }

        h1 {
            margin-bottom: 20px;
        }

        input {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            border-radius: 6px;
            border: none;
            font-size: 14px;
        }

        button {
            width: 100%;
            padding: 12px;
            margin-top: 10px;
            background-color: #00a2ff;
            border: none;
            border-radius: 6px;
            color: white;
            font-size: 16px;
            cursor: pointer;
            transition: background 0.2s;
        }

        button:hover {
            background-color: #0080cc;
        }

        .mensaje {
            margin-top: 15px;
            font-size: 14px;
            color: #a0ffa0;
        }

        hr {
            margin: 20px 0;
            border: 1px solid #555;
        }
    </style>
</head>
<body>

<div class="login-container">
    <h1>Korbox</h1>

    <h3>Iniciar sesión</h3>
    <input type="email" id="usuario" placeholder="Correo o usuario">
    <input type="password" id="password" placeholder="Contraseña">
    <button onclick="login()">Entrar</button>

    <hr>

    <h3>Registro</h3>
    <input type="email" id="nuevoUsuario" placeholder="Nuevo correo">
    <input type="password" id="nuevaPassword" placeholder="Nueva contraseña">
    <button onclick="registrar()">Crear cuenta</button>

    <div class="mensaje" id="mensaje"></div>
</div>

<!-- FIREBASE (usuarios reales) -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>

<script>
// ===== USUARIOS REALES PARA KORBOX =====
// REEMPLAZA ESTOS DATOS CON LOS TUYOS DE FIREBASE

const firebaseConfig = {
    apiKey: "TU_API_KEY",
    authDomain: "TU_PROYECTO.firebaseapp.com",
    projectId: "TU_PROYECTO",
    appId: "TU_APP_ID"
};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();

function login() {
    let usuario = document.getElementById("usuario").value;
    let password = document.getElementById("password").value;

    if (usuario === "" || password === "") {
        document.getElementById("mensaje").innerText = "Completa todos los campos";
        return;
    }

    auth.signInWithEmailAndPassword(usuario, password)
        .then(() => {
            document.getElementById("mensaje").innerText = "Bienvenido a Korbox " + usuario;
        })
        .catch((error) => {
            document.getElementById("mensaje").innerText = "Error: " + error.message;
        });
}

function registrar() {
    let nuevoUsuario = document.getElementById("nuevoUsuario").value;
    let nuevaPassword = document.getElementById("nuevaPassword").value;

    if (nuevoUsuario === "" || nuevaPassword === "") {
        document.getElementById("mensaje").innerText = "Completa los datos para registrarte";
        return;
    }

    auth.createUserWithEmailAndPassword(nuevoUsuario, nuevaPassword)
        .then(() => {
            document.getElementById("mensaje").innerText = "Cuenta creada en Korbox";
        })
        .catch((error) => {
            document.getElementById("mensaje").innerText = "Error: " + error.message;
        });
}

firebase.auth().onAuthStateChanged((user) => {
    if (user) {
        document.getElementById("mensaje").innerText = "Sesion activa: " + user.email;
    }
});
</script>

</body>
</html>
