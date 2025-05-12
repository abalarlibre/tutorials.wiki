Si al intentar descargar torrents nos encontramos que el router de la Xunta de Galicia **bloquea** las conexiones P2P, podemos usar una VPN para evitar los bloqueos. En esta guía se explica desde cómo **crear una cuenta** de Proton VPN, hasta cómo asignar la conexión a qBittorrent para poder descargar torrents.
## Paso 1: Instalar OpenVPN
Para poder conectarnos a la VPN necesitamos un programa que se encargue de ello. Este será OpenVPN, un daemon VPN [open source](https://github.com/OpenVPN/openvpn) y gratuito.
Para instalarlo, ejecuta estos comandos en la terminal de Linux:

    sudo apt update
    sudo apt install openvpn

## Paso 2: Preparar ProtonVPN
Para poder conectarse a la red de Proton, necesitamos una cuenta. Como la red de la Xunta de Galicia bloquea la web de Proton, vamos a tener que usar uno de los dos siguientes métodos:

 1. Acceder al sitio web desde otra red
 2. Usar extensiones VPN de Google Chrome

El método está a tu elección. Si vas a usar el segundo, te recomendamos que uses [esta VPN](https://chromewebstore.google.com/detail/omghfjlpggmjjaagoclmmobgdodcjboh).

Para crear tu cuenta, accede a  y sigue los pasos indicados.

## Paso 3: Obtener tus claves

Ve a https://account.protonvpn.com/account-password#openvpn y ve a la zona de OpenVPN. Ahí verás lo siguiente:

![image](https://github.com/user-attachments/assets/3f3f1ade-ca47-4b9d-9120-90a00000bbec)

Copia el usuario y contraseña a un archivo donde las puedas guardar, llamado `.openvpn-pass.txt`. Nuestra recomendación es que lo guardes en `/home/usuario/.openvpn-pass.txt`. Asegúrate de guardarlo en este formato:

    username
    password

Una vez tengas eso listo, es hora de descargar el archivo de configuración. Ve a https://account.protonvpn.com/downloads#openvpn-configuration-files y baja hasta *Archivos de configuración de OpenVPN*. Estas son las casillas que debes marcar:

- [x] GNU/Linux
- [x] TCP
- [x] Configuraciones del servidor gratuito

> [!IMPORTANT]  
> El protocolo escogido **debe ser siempre TCP**. Esto permitirá que nos podamos conectar a la VPN desde algún puerto específico, como el 443 en este caso.

Cuando llegues a donde pone *Seleccionar archivo de configuración y descargar*, baja en la lista para descargar el que quieras. La idea es que busques el que tenga la carga más baja posible, para que la conexión sea la mejor. Por ejemplo, en este caso la mejor opción sería `US-FREE#91`:

![US-FREE#91 con 80% de carga](https://github.com/user-attachments/assets/9b8ad831-f05d-45f4-a9c1-03f221855bd1)

Aunque puedes escoger de cualquier país, recomendamos que uses las de Estados Unidos.

## Paso 4: Modificar el archivo

Una vez descargado, el archivo no está listo aún. Debemos editarlo para que solamente se conecte al puerto 443 y para que use las contraseñas que creamos antes.

Abre el archivo que acabas de descargar y busca estas líneas. Suelen ser de la línea 38 a la 46.

![image](https://github.com/user-attachments/assets/810fd56c-3a3f-4f0a-82f0-994ecdc682ea)

Como puedes ver, hay dos líneas que acaban con dos puertos: el 8443 y el 7770. Debemos borrar esas líneas para que no se intente conectar a puertos bloqueados.

Además, tenemos que añadir otra línea más para que coloque nuestro usuario y contraseña:

    auth-user-pass /home/usuario/.openvpn-pass.txt

## Paso 5: Encender la VPN

Guarda el archivo. Ahora es cuando ejecutamos el comando para abrir finalmente la VPN:

    sudo openvpn tu-archivo-vpn.ovpn

Después de esto, ya puedes ir a https://ipleak.net/ y comprobar que tu VPN ya está funcionando correctamente.

## Paso 6: Mapearla a qBittorrent

Para que qBittorrent use el tráfico de red de OpenVPN, tenemos que configurarlo de determinada manera.

Abre qBittorrent y pulsa en el botón de configuración.

![image](https://github.com/user-attachments/assets/77ae463a-5fdd-4132-84bf-20e59adf0616)

En el menú de preferencias, ve a *Avanzado* y de ahí hasta *Interfaz de red*. Una vez ahí, selecciona *tun0* (también puede ser *tun1*, por ejemplo).

![image](https://github.com/user-attachments/assets/9a6195c0-29fb-4e0e-b8a4-5bfba699d140)

¡Y ya está! A partir de ahora qBittorrent usará la conexión de Proton OpenVPN.