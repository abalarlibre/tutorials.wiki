# Cómo instalar Proton VPN con OpenVPN (y asignarlo a qBittorrent)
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

Para crear tu cuenta, accede a [https://account.protonvpn.com/signup?plan=free&ref=noupsell](https://account.protonvpn.com/signup?plan=free&ref=noupsell) y sigue los pasos indicados.

## Paso 3: Obtener tus claves

Ve a [https://account.protonvpn.com/account-password#openvpn](https://account.protonvpn.com/account-password#openvpn) y ve a la zona de OpenVPN. Ahí verás lo siguiente:

![image](https://github.com/user-attachments/assets/3f3f1ade-ca47-4b9d-9120-90a00000bbec)

Copia el usuario y contraseña a un archivo donde las puedas guardar, llamado `.openvpn-pass.txt`. Nuestra recomendación es que lo guardes en `/home/usuario/.openvpn-pass.txt`. Asegúrate de guardarlo en este formato:

    username
    password

Una vez tengas eso listo, es hora de descargar el archivo de configuración. Ve a [https://account.protonvpn.com/downloads#openvpn-configuration-files](https://account.protonvpn.com/downloads#openvpn-configuration-files) y baja hasta *Archivos de configuración de OpenVPN*. Estas son las casillas que debes marcar:

- [x] GNU/Linux
- [x] TCP
- [x] Configuraciones del servidor gratuito

> [!IMPORTANT]  
> El protocolo escogido **debe ser siempre TCP**. Esto permitirá que nos podamos conectar a la VPN desde algún puerto específico, como el 443 en este caso.