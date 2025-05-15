# INFORME

### Paso 1: ingresamos a nuestra carpeta de trabajo
````
PS C:\Users\Diego > cd "C:\Users\Diego\OneDrive\Escritorio\Programacion Orientada"
````
### Paso 2: generamos una clave de ssh usando el siguiente comando 
```
C:\Users\Diego\OneDrive\Escritorio\Programacion > Orientadassh-keygen -t ed25519 -c "124049121@upq.edu.mx"
```
### Paso 3: utiliza "dir" para poder ver los archivos generados
````
C:\Users\Diego\OneDrive\Escritorio\Programacion Orientada > dir 
````
### Paso 4: Usa el comando "cd" para volver a la carpeta raíz y despues accede al archivo .ssh
````
C:\Users\Diego\OneDrive\Escritorio\Programacion Orientada > cd 
C:\Users\Diego > cd .ssh
C:\Users\Diego\.ssh >
````
### Paso 5: Usa el siguiente comando para ver la clave publica de SSH
````
C:\Users\Diego\.ssh > cat id_ed25519.pub
````
### Paso 6: usa el siguiente comando para poder iniciar el agente ssh
````
λ eval "$(ssh-agent -s)"
  Agent pid 1954
````
### Paso 7: Probar la conexion SSH con GitHub y verificar que la clave SSH este configurada correctamente 
````
λ ssh -T git@github.com 
  Hi Diego-215! You've successfully authenticated, but GitHub does not provide shell access.
````
### Paso 8: accedemos a nuestra carpeta de trabajo
````
λ cd '/c/Users/Diego/OneDrive/Escritorio/Programacion Orientada'
````
### Paso 9: usar el siguiente comando para enlistar los archivos y carpetas del directorio actual
````
λ ll
total 6
-rw-r--r-- 1 Diego 197609 444 may. 11 00:03 HolaMundo.class
-rw-r--r-- 1 Diego 197609 108 may. 11 00:04 HolaMundo.java
drwxr-xr-x 1 Diego 197609   0 may.  9 07:59 programa_01/
drwxr-xr-x 1 Diego 197609   0 may. 12 08:16 Programa_02/
drwxr-xr-x 1 Diego 197609   0 may.  9 08:00 Tryout/
````
### Paso 10: usa el siguiente comando para ver el historial de commit de el repositorio 
````
λ git log
commit d0165930e479e479c10ac8e2e9f723a1571fcb59 (HEAD -> mainls, origin/mainls)
Author: Diego-215 <124049121@upq.edu.mx>
Date:   Mon May 12 08:07:03 2025 -0600

    primer commit
````
### Paso 11: subimos los commits locales al repositorio remoto
````
λ git push -u origin mainls
branch 'mainls' set up to track 'origin/mainls'.
Everything up-to-date
````
![texto alternativo](https://res.cloudinary.com/demo/image/upload/c_crop,g_auto,h_250,w_200/docs/globos-aerostáticos.jpg)