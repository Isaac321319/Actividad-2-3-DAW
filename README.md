# Actividad 2.3

Isaac Cabria Diez  
DAW  
19/11/2026

## Parte A. Ampliar Apache con módulos

### 1. Lista los módulos activos con apache2ctl -M y explica para qué sirven cinco de ellos.

![Captura 1](imagenes/f0eac94ae59521f16a88c55c59ad86c9ea4f6d08.png)

- **core_module**: Núcleo del servidor web de apache, gestiona funciones básicas sin cargar módulos adicionales

- **so_module**: Permite cargar módulos y librerías dinámicas (DSO) al iniciar o reiniciar el servidor sin recompilar.

- **watchdog_module**: Proporciona hooks programáticos para que otros módulos ejecuten tareas periódicas en segundo plano.

- **http_module**: Núcleo básico gestiona las peticiones principales y los módulos (mod\_\*) añaden funcionalidades específicas

### 2. Desactiva el módulo autoindex y comprueba que una carpeta sin fichero index devuelve 404 en lugar de un listado de ficheros:

- sudo a2dismod -f autoindex

- sudo systemctl restart apache2

- sudo mkdir -p /var/www/html/prueba

- sudo touch /var/www/html/prueba/fichero.txt

- curl -I <http://localhost/prueba/>

![Captura 2](imagenes/de6b601ffb79b0e588a2a6fc3076041b08ab8fd7.png)

Primero se desactiva el módulo autoindex, y se reinicia el servicio de apache2. Al terminar el reinicio se crea la carpeta de prueba en /var/www/html/ y se crea el archivo fichero.txt en el mismo. Al realizar todos estos pasos se comprueba la conexión a localhost en la carpeta de prueba para verificar que lo encuentra como “No encontrado”.

### 3. Vuelve a activarlo al terminar si lo necesitas (sudo a2enmod autoindex).

![Captura 3](imagenes/a84d431f77da9ae4a318279bdbb58eb8ba9de4af.png)

Vuelvo a iniciar el servicio autoindex.

### 4. Activa los módulos rewrite y headers:

- sudo a2enmod rewrite headers

- sudo systemctl restart apache2

![Captura 4](imagenes/8e794757842b589de6a66f2c241f44e04f3a547d.png)

Activo ambos módulos a la vez, rewrite y headers.

### 5. Crea el fichero /var/www/html/productos/25.html:

- sudo mkdir -p /var/www/html/productos

- echo "\<h1\>Producto 25\</h1\>" \| sudo tee /var/www/html/productos/25.html

![Captura 5](imagenes/88f02a4c0b845753b86e7a2c7916be17bb25341f.png)

Creo la carpeta de productos en /var/www/html/ e indico que sobrescriba el fichero de 25.html para que ponga un encabezado h1 que diga “Producto 25”

### 6. Añade esta regla de reescritura dentro del bloque \<VirtualHost \*:80\> de /etc/apache2/sites-available/000-default.conf, recarga Apache y comprueba que <http://localhost/producto/25> muestra el producto 25:

- RewriteEngine On

- RewriteRule ^/producto/(\[0-9\]+)\$ /productos/\$1.html \[L\]

Yendo al directorio /etc/apache2/sites-available/ y realizando un sudo nano en 000-default.conf, añado las siguientes reglas de reescritura

![Captura 6](imagenes/f56b415d09f131cf46508e734f05ae04176c0b0a.png)

Con curl –I:

![Captura 7](imagenes/13a4a2c5a52d812a354ff76c12846a37176459ad.png)

Navegador Web:

![Captura 8](imagenes/00343bb05563c9505294cd2b9778ac2ba8752a84.png)

### 7. Crea /etc/apache2/conf-available/cabeceras-seguridad.conf con estas tres cabeceras:

- Header always set X-Content-Type-Options "nosniff"

- Header always set X-Frame-Options "SAMEORIGIN"

- Header always set Referrer-Policy "strict-origin-when-cross-origin"

![Captura 9](imagenes/a6be7582c452abf5316085dc72ac0b0d666c10f9.png)

(Aquí está el archivo con estos contenidos)

### 8. Actívalo, recarga y verifica que las cabeceras aparecen en la respuesta:

- sudo a2enconf cabeceras-seguridad

- sudo systemctl reload apache2

- curl -I <http://localhost>

![Captura 10](imagenes/8de477cc027b1658e04fee2883beb8c6f4f733fd.png)

Al recargar el servidor apache y hacer un curl, podemos ver que la configuracion se ha realizado correctamente

### 9. Consulta <http://localhost/server-status> desde el propio servidor (por ejemplo, con curl <http://localhost/server-status>) y explica tres de los datos que muestra.

![Captura 11](imagenes/3ee45d894fb6c596e8dbedbda5d75f5dfd1fb84a.png)

1.- **Server Version**: Apache/2.4.66 (Ubuntu): indica la versión del servidor web Apache que está instalado y funcionando en el sistema operativo Ubuntu.

2.- **Server uptime**: 3 minutos 5 segundos: indica el tiempo que lleva funcionando el servidor desde su último reinicio. En este caso, lleva activo 3 minutos y 5 segundos.

3.- **49 idle workers**: indica que hay 49 trabajadores disponibles, es decir, están libres y preparados para atender nuevas peticiones de los usuarios. Actualmente, solo hay 1 trabajador ocupado.

## Parte B. Varios sitios en un servidor

### 1. Crea las carpetas y una página de inicio distinta para cada sitio:

- sudo mkdir -p /var/www/empresa1 /var/www/empresa2

- echo "\<h1\>Empresa 1\</h1\>" \| sudo tee /var/www/empresa1/index.html

- echo "\<h1\>Empresa 2\</h1\>" \| sudo tee /var/www/empresa2/index.html

![Captura 12](imagenes/972cf99fe6c7def317ebdf59893b7cb850383502.png)

### 2. Crea /etc/apache2/sites-available/empresa1.conf con este contenido y, a partir de él, crea empresa2.conf adaptándolo:

\<VirtualHost \*:80\>

ServerName empresa1.local

ServerAlias [www.empresa1.local](https://www.empresa1.local)

DocumentRoot /var/www/empresa1

ErrorLog \${APACHE_LOG_DIR}/empresa1_error.log

CustomLog \${APACHE_LOG_DIR}/empresa1_access.log combined

\</VirtualHost\>

Empresa1:

![Captura 13](imagenes/c3af9d77779bbd5f66799c8c3b7ab23c353ade0c.png)

Empresa2:

![Captura 14](imagenes/2c6e7719e80bf9f40f832771110f31df4a519ce1.png)

### 3. Activa los sitios, comprueba la configuración y recarga:

- sudo a2ensite empresa1 empresa2

- sudo apache2ctl configtest

- sudo apache2ctl -S

- sudo systemctl reload apache2

![Captura 15](imagenes/baf3531cf77f6d017da428e8c7027843e23196bf.png)Enciendo los sitios de empresa1 y empresa2, miro a ver si la configuración esta bien escrita y con apache2ctl –S, reviso los VirtualHosts que estan encendidos, despues de verlo, recargo el servicio

### 4. Añade los nombres al fichero hosts del equipo cliente (/etc/hosts en Linux, C:\Windows\System32\drivers\etc\hosts en Windows), poniendo la IP del servidor seguida de los nombres, y comprueba que cada nombre muestra su página. Desde el propio servidor puedes probar sin tocar hosts:

- curl -H "Host: empresa2.local" <http://localhost>

Hecho con Curl:

![Captura 16](imagenes/241256c74492452bfa5cc17e272a69fcc7ba3b61.png) Navegador:

![Captura 17](imagenes/5f4fc959b30436b48723ba715a9cbcdf85332420.png)![Captura 18](imagenes/3ffc123d719bdd546ca00392b6e49036916e7538.png)

### 5. Accede al servidor por su IP. ¿Qué sitio aparece y por qué? Interpreta la salida de apache2ctl -S.

![Captura 19](imagenes/ac8aae6c8e0a15aa4fdbf78912a21882c0f49e4b.png)

Aparece la página de por defecto de apache2 ya que en 000-default.config no se ha configurado que se cambie la ruta de su index.html en /var/www, por otra, este se apuntará a /var/www/html hasta que se cambie

Salida en curl –I:

![Captura 20](imagenes/18dc1e8027d44c41b27eb157b59da1a4f7ff6c00.png)

### 6. Comprueba qué ocurre con lo configurado en la parte A en los nuevos sitios y explica el porqué de cada resultado:

- curl -I -H "Host: empresa1.local" <http://localhost>: ¿Aparecen las cabeceras de seguridad?

![Captura 21](imagenes/bb967f261f9a0b8bcf68b8ffb40be0d828b90e0b.png)

Aparecen, ya que está puesto en las configuraciones activadas de la carpeta de apache2 en cabeceras-seguridad.conf

- curl -H "Host: empresa1.local" <http://localhost/producto/25>:

![Captura 22](imagenes/480ca3f6ffd1798a1fd03948c911f720d4766584.png)

Aqui no, ya que no se ha encontrado la pagina

(He intentado ver si se podia reescribiendo la URL y morado ficheros .conf, pero no sale)

### 7. Crea un tercer sitio, admin.empresa1.local, con su propia carpeta y página de inicio, que escuche solo en el puerto 8080 (\<VirtualHost \*:8080\>). Necesitas la directiva Listen 8080 en /etc/apache2/ports.conf: si no la añadiste en la práctica 2, hazlo ahora. Si el cortafuegos está activo, abre el puerto con sudo ufw allow 8080/tcp.

Creacion del .conf

![Captura 23](imagenes/849a02faf91a42260c2b1d0f7882a96c6dc5439b.png)

Crear Pagina admin-empresa1

![Captura 24](imagenes/a6af1c83e8504d021420a7fecfb24df5b27380e7.png)

Asignación de directiva:

![Captura 25](imagenes/f7959c4d60d0582d9f4679143858d67678a38a43.png)

Abriendo el puerto 8080

![Captura 26](imagenes/bb9db36dc5d24d3c418b34d9021b972c76ebb924.png)

Comprueba <http://admin.empresa1.local:8080> y explica qué aparece al pedir <http://admin.empresa1.local> (puerto 80).



