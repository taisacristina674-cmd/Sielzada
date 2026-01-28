<!DOCTYPE html>  
<html lang="pt-BR">  
<head>  
<meta charset="utf-8">  
<meta name="viewport" content="width=device-width, initial-scale=1">  
<title>Sielzada</title>  
  
<style>  
body{  
    margin:0;  
    min-height:100vh;  
    background:black;  
    font-family:Arial, sans-serif;  
    color:white;  
    display:flex;  
    align-items:center;  
    justify-content:center;  
}  
.card{  
    background:#111;  
    padding:30px;  
    border-radius:16px;  
    width:100%;  
    max-width:400px;  
    text-align:center;  
    box-shadow:0 0 30px rgba(29,68,184,.6);  
}  
input{  
    width:100%;  
    padding:14px;  
    border-radius:10px;  
    border:1px solid #1d44b8;  
    background:black;  
    color:white;  
    margin-top:10px;  
}  
button{  
    margin-top:20px;  
    width:100%;  
    padding:14px;  
    border:none;  
    border-radius:10px;  
    background:linear-gradient(135deg,#1d44b8,#2563eb);  
    color:white;  
    font-weight:bold;  
    cursor:pointer;  
}  
.hidden{display:none;}  
.toggle{  
    margin-top:10px;  
    padding:10px;  
    border:1px solid #555;  
    border-radius:10px;  
}  
</style>  
</head>  
  
<body>  
  
<!-- LOGIN -->  
<div id="login" class="card">  
    <h1>Sielzada</h1>  
    <p>Digite a senha para continuar</p>  
    <input type="password" id="senha" placeholder="Senha">  
    <button onclick="login()">Entrar</button>  
</div>  
  
<!-- APP -->  
<div id="app" class="card hidden">  
    <h2>Acesso liberado ✅</h2>  
  
    <div class="toggle">Precisão Full</div>  
    <div class="toggle">Reduzir Recuo</div>  
    <div class="toggle">Remover Input Lag</div>  
  
    <button onclick="abrir()">ABRIR O FREE FIRE</button>  
</div>  
  
<script>  
const SENHA_CORRETA = "SIEL123"; // 👈 MUDE AQUI SE QUISER  
  
function login(){  
    const s = document.getElementById("senha").value;  
    if(s === SENHA_CORRETA){  
        document.getElementById("login").classList.add("hidden");  
        document.getElementById("app").classList.remove("hidden");  
    }else{  
        alert("Senha incorreta");  
    }  
}  
  
function abrir(){  
    alert("Abrindo Free Fire...");  
    window.location.href = "freefireth://";  
}  
</script>  
  
</body>  
</html>  
