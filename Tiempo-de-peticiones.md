Para modificar los tiempos de petición de una araña se configura en el archivo. Por defecto se realizan peticiones cada 16 segundo pero es posible que peticiones repetitivas causen problemas en el servidor, y actualmente ya existen mecanismos de seguridad que si detectan este tipo de llamadas lo detecten como un ataque y denieguen las peticiones. Para cambiar estos tiempos se ha de insertar la etiqueta en el archivo settings

`# Configure maximum concurrent requests performed by Scrapy (default: 16)`
`CONCURRENT_REQUESTS = 60`

En esta etiqueta se le indica el tiempo que existe entre peticiones en segundos