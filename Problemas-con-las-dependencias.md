Algunas veces se tiene problemas con la resolución de nombres cuando se intentan descargar algunas dependencias desde repositorios remotos.

Para esto simplemente agregamos el nombre en la lista del archivo host:

En caso de MacOs:
1. Abrimos una terminal y escribimos "sudo nano /private/etc/hosts" (sin comillas)
2. ingresamos la contraseña para poder ver/editar el archivo
3. Agregamos la dirección junto al host que no reconoce. En mi caso, no reconocía el repositorio de "repo.maven.apache.org" (que tiene como ip 146.75.124.215) por lo que lo agregué así como se muestra en la siguiente imagen:

![Screen Shot 2023-10-24 at 7 06 56 PM](https://github.com/melo47/bff-calidosos/assets/71089477/e7fb48ab-fed5-4257-b72f-4931093fb783)


4. Por último guardamos y debería funcionar!!!.