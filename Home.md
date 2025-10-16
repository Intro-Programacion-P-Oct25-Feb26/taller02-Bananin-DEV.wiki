Welcome to the taller02-Bananin-DEV wiki!
# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
<img width="730" height="169" alt="Captura de pantalla 2025-10-16 115537" src="https://github.com/user-attachments/assets/38ef0e95-2e45-4c88-9952-7db388e118d7" />

2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
<img width="898" height="499" alt="Captura de pantalla 2025-10-16 120657" src="https://github.com/user-attachments/assets/83badc6b-df95-4e2d-b44d-620b110c0900" />

3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:

```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
```
<img width="1146" height="610" alt="Captura de pantalla 2025-10-16 115659" src="https://github.com/user-attachments/assets/7633d611-ced6-4651-bbde-2b45f56bc952" />



4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
5. Ejecutar el comando
```
git status
```
Analizar la salida en consola
<img width="708" height="211" alt="Captura de pantalla 2025-10-16 115852" src="https://github.com/user-attachments/assets/2104eebc-84ab-4d5c-9cdb-a24e013fd160" />

6. Ejecutar el comando

```
git add .
```

7. Ejecutar el comando

```
git commit -a -m "primer commit"
```
<img width="717" height="277" alt="Captura de pantalla 2025-10-16 115913" src="https://github.com/user-attachments/assets/4242c59c-3759-4235-8e01-94c25fe6c1e6" />

8. Ejecutar el comando

```
git push
```
Es posible que deba usar el proceso de autenticación con el token (creado previamente)

<img width="720" height="194" alt="Captura de pantalla 2025-10-16 115923" src="https://github.com/user-attachments/assets/70681087-82f7-44ce-8071-01fec09d335a" />

9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

<img width="1139" height="591" alt="Captura de pantalla 2025-10-16 115947" src="https://github.com/user-attachments/assets/76d71dae-6317-43eb-8afc-013972c106c1" />

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```
<img width="873" height="137" alt="Captura de pantalla 2025-10-16 120017" src="https://github.com/user-attachments/assets/ec07b177-7f73-445c-9729-9541a52f88da" />

11. Ejecutar el comando

```
git add .
```
En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```
<img width="732" height="291" alt="Captura de pantalla 2025-10-16 120039" src="https://github.com/user-attachments/assets/75455533-a710-458a-b09a-ff488ee013f9" />

13. Ejecutar el comando

```
git push
```

14. Verificar que el repositorio en su cuenta de github esté actualizado.
<img width="1139" height="591" alt="Captura de pantalla 2025-10-16 115947" src="https://github.com/user-attachments/assets/3a811a9b-2849-4520-a64d-ed6a2a3141fe" />


15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
<img width="898" height="499" alt="Captura de pantalla 2025-10-16 120657" src="https://github.com/user-attachments/assets/a6240411-2819-437c-b1d1-5ac6b6d85370" />


16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```
<img width="915" height="291" alt="Captura de pantalla 2025-10-16 120120" src="https://github.com/user-attachments/assets/732ecdcf-69b5-4b73-890d-a2f26efd53ae" />

17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)

18. Ejecutar el comando

```
git status
```
Analizar la salida en consola

19. Ejecutar el comando

```
git add .
```

20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```
<img width="716" height="260" alt="Captura de pantalla 2025-10-16 120155" src="https://github.com/user-attachments/assets/5d12c908-4f1f-452f-8676-3c30b1a3afdd" />


21. Ejecutar el comando

```
git push
```
<img width="752" height="179" alt="Captura de pantalla 2025-10-16 120213" src="https://github.com/user-attachments/assets/bf510d2c-75a8-4bf7-a47a-161962ac969b" />

22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.


23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub

<img width="1149" height="511" alt="Captura de pantalla 2025-10-16 120331" src="https://github.com/user-attachments/assets/d71036f3-3e5b-4f4b-9367-92d8ecfe32dd" />


```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.

24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.

25. Verificar la integración del Cambio

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
  
*Este cambio fue hecho en GitHub
<img width="728" height="258" alt="Captura de pantalla 2025-10-16 120250" src="https://github.com/user-attachments/assets/60e43ae2-d420-4e75-addc-6d92dca1ee67" />
