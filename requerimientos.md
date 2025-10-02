### Feature: Registro y login
- **Escenario: Login con email y contraseña**  
  Dado que existe un usuario con email y contraseña válidos  
  Cuando introduce sus credenciales y envía el formulario  
  Entonces accede a la aplicación y ve su página de inicio  

- **Escenario: Login con proveedor externo (Google/Apple)**  
  Dado que estoy en la pantalla de login  
  Cuando selecciono “Continuar con Google/Apple” y autorizo  
  Entonces accedo a la aplicación con mi cuenta enlazada  

### Feature: Edición de perfil
- **Escenario: Actualizar nombre y email**  
  Dado que estoy autenticado en /profile  
  Cuando edito el nombre y/o email y guardo  
  Entonces veo un mensaje de éxito y los datos quedan actualizados  