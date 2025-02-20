Desplegamos la máquina:

![image](https://github.com/user-attachments/assets/a5eb9590-c747-42fe-b42d-1ee4541664ac)

Comprobamos que tenemos comunicación con ella:

![image](https://github.com/user-attachments/assets/6414faaf-7315-4132-b102-aceee15cad03)

Realizamos un escaneo de puertos con Nmap:

![image](https://github.com/user-attachments/assets/0c81866b-ae8a-4b9d-8e2d-19029d371ef0)

![image](https://github.com/user-attachments/assets/64e356f4-5a97-47de-9f0a-07d35ea9514d)

Vemos que están abiertos el puerto 22 SSH y el puerto 80 http, abrimos el navegador y vemos que se trata de un servidor web Apache.

Con gobuster podemos buscar directorios ocultos y encontramos secret.php:

![image](https://github.com/user-attachments/assets/4bdbfcb9-5557-45c1-83bc-2f237135f6d5)

![image](https://github.com/user-attachments/assets/7fd61aaf-b2bd-4734-a311-79330f4c5925)

Esta página nos da una pista, un nombre de usuario que podemos usar para lanzar un ataque de fuerza bruta por ssh:

![image](https://github.com/user-attachments/assets/5eec52c1-04e4-43fc-b8a6-4668ed4bb862)

![image](https://github.com/user-attachments/assets/75ad8bcd-6c4f-4eda-be71-231977c950a9)

Empezamos con la escalada de privilegios comprobando con sudo -l si mario puede ejecutar algo como root y encontramos:

![image](https://github.com/user-attachments/assets/6ee99b13-ca98-4a4d-9d48-56bd5ac240fb)

Ayudándonos de GTFOBins podemos explotar el binario vim para escalar privilegios:

![image](https://github.com/user-attachments/assets/470f51e4-3398-413d-917d-d8b224454f1b)

![image](https://github.com/user-attachments/assets/fb78bd58-6ef6-43f3-8325-ad95f48cdd6a)






