# Guía de Práctica y Apuntes: Bloqueo de Sitios Maliciosos y Publicidad con Pi-hole en Docker

<p align="center">
<img src="./images/pi-hole.png" width="200px"/>
</p>

---

## 🎯 Objetivos de la Sesión

- Comprender el funcionamiento del **filtrado a nivel de DNS** (*DNS Sinkhole*).
- Desplegar **Pi-hole v6** en un contenedor utilizando **Docker Compose**.
- Configurar la persistencia de datos, variables de entorno y seguridad básica.
- Redirigir el tráfico DNS de clientes individuales o de toda la red local hacia Pi-hole.
- Añadir listas de bloqueo personalizadas (*Adlists*) y actualizar la base de datos de gravedad (*Gravity*).
- Verificar el funcionamiento del filtrado mediante herramientas de diagnóstico de red.

---

## 🧠 1. Fundamentos Teóricos: ¿Cómo funciona Pi-hole?

Pi-hole actúa como un **servidor DNS intermedio (DNS Sinkhole)** para la red local:

1. **Petición DNS:** Cuando un dispositivo intenta conectarse a un dominio (ej. `ads.example.com`), consulta al servidor DNS configurado (Pi-hole).
2. **Filtrado:** Pi-hole verifica si el dominio solicitado coincide con alguna de sus listas negras o reglas de bloqueo.
   - **Si está en la lista negra:** Pi-hole no resuelve la IP real (devuelve `0.0.0.0` o `NXDOMAIN`), bloqueando la conexión antes de que se descargue el contenido.
   - **Si es legítimo:** Reenvía la consulta a un servidor DNS ascendente (*upstream*) configurado (Cloudflare, Google, Quad9, etc.) y devuelve la IP correcta al cliente.

> [!NOTE]
> **Ventaja clave:** El bloqueo ocurre a nivel de red antes de establecer la conexión HTTP/HTTPS, lo que ahorra ancho de banda y protege a todos los dispositivos (incluso Smart TVs y dispositivos IoT) sin necesidad de extensiones en el navegador.

---

## 📋 2. Requisitos Previos

Antes de comenzar el despliegue, asegúrate de contar con:

- Docker y Docker Compose instalados en el equipo/servidor anfitrión.
- Permisos de administración (`sudo` / `root`).
- Puerto `53` libre en la máquina anfitriona (en Linux, verificar que no esté ocupado por `systemd-resolved` o `dnsmasq`).

---

## 🚀 3. Despliegue con Docker Compose

### 3.1. Definición del archivo `docker-compose.yml`

Para garantizar un despliegue reproducible y estable en un entorno de producción o laboratorio, creamos el archivo `docker-compose.yml` fijando la versión de la imagen y personalizando los parámetros clave:

```yaml
services:
  pihole:
    container_name: pihole
    # Recomendación pedagógica: fijar versión para evitar roturas por cambios inesperados
    image: pihole/pihole:2026.07.2
    ports:
      # Puerto DNS estándar (debe escuchar tanto en TCP como en UDP)
      - "53:53/tcp"
      - "53:53/udp"
      # Panel de administración web (HTTP / HTTPS)
      - "80:80/tcp"
      - "443:443/tcp"
      # Descomentar si se usa Pi-hole como servidor DHCP:
      #- "67:67/udp"
      # Descomentar si se usa Pi-hole como servidor NTP:
      #- "123:123/udp"
    environment:
      # Zona horaria para sincronizar logs y métricas
      TZ: 'Europe/Madrid'
      # Contraseña de acceso al panel web de administración
      FTLCONF_webserver_api_password: 'TuM4gníficaNuev4C0ntraseña'
      # Escucha en todas las interfaces dentro de la red en modo bridge de Docker
      FTLCONF_dns_listeningMode: 'ALL'
    volumes:
      # Persistencia de bases de datos, listas y configuración
      - './etc-pihole:/etc/pihole'
      # Configuración personalizada de dnsmasq (opcional en v6, necesario para migraciones desde v5)
      #- './etc-dnsmasq.d:/etc/dnsmasq.d'
    cap_add:
      # Capacidades de Linux necesarias para gestión de red y reloj del sistema
      - NET_ADMIN
      - SYS_TIME
      - SYS_NICE
    restart: unless-stopped
```

### 3.2. Puntos Clave de la Configuración

- **`image`:** Se recomienda utilizar una etiqueta de versión específica (ej. `2026.07.2`) en lugar de `latest` para asegurar estabilidad y reproducibilidad.
- **`TZ`:** Configura la zona horaria adecuada (ej. `Europe/Madrid`) para que las gráficas y registros temporales del panel web coincidan con la hora local.
- **`FTLCONF_webserver_api_password`:** Define la contraseña de acceso al panel web. Si no se especifica, Docker generará una contraseña aleatoria en los logs del contenedor.
- **`FTLCONF_dns_listeningMode: 'ALL'`:** Permite que Pi-hole responda consultas DNS provenientes de interfaces virtuales de Docker (modo *bridge*).
- **`volumes`:** Garantiza la persistencia de las listas y la configuración del contenedor tras reinicios o actualizaciones.

---

### 3.3. Puesta en Marcha del Servicio

Iniciamos el contenedor en segundo plano (*detached mode*):

```bash
docker compose up -d
```

Para verificar que el contenedor se inició correctamente y revisar los logs:

```bash
docker compose ps
docker compose logs -f pihole
```

---

## 🖥️ 4. Acceso y Panel de Control

1. Abre un navegador web e ingresa a:

   ```text
   http://<IP_O_DOMINIO_DEL_SERVIDOR>:80
   ```

2. Introduce la contraseña configurada en el parámetro `FTLCONF_webserver_api_password`.
![Inicio de sesión en Pi-hole](./images/pihole-logging.png)

3. Una vez autenticado, accederás al **Dashboard** principal, donde podrás observar métricas en tiempo real: número total de consultas, porcentaje de bloqueo y dominios en lista negra.

![Dashboard de Pi-hole](./images/pihole-dashboard.png)

---

## ⚙️ 5. Configuración de Clientes y Red

Para que los dispositivos utilicen el filtrado de Pi-hole, deben enviar sus peticiones DNS a la IP del contenedor.

> [!WARNING]
> **Concepto clave:** Pi-hole no inspecciona el contenido del tráfico HTTP/HTTPS ni actúa como proxy web; únicamente decide si resuelve o no las direcciones de dominio solicitadas.

### Opción A: Configuración en un Cliente Individual (Recomendado para pruebas de laboratorio)

Configura manualmente la dirección IP de Pi-hole como servidor DNS primario en la interfaz de red del equipo de pruebas.

![Cambio de servidor DNS en cliente](./images/change-DNS.png)

> [!TIP]
> **Resolución de problemas en Linux:**
> En distribuciones Linux modernas, el servicio `systemd-resolved` o `NetworkManager` puede cachear consultas locales.
>
> - Verifica el archivo `/etc/resolv.conf`.
> - Si es necesario reiniciar el gestor de red:
>
>   ```bash
>   sudo systemctl restart NetworkManager
>   ```

---

### Opción B: Configuración a Nivel de Red Global (Router)

Para proteger todos los dispositivos de la red local automáticamente:

1. Accede al panel de administración del router.
2. En la sección **LAN / DHCP Server**, cambia el **DNS Primario** por la IP estática del servidor donde corre Pi-hole.
3. Guarda los cambios y renueva la concesión DHCP en los clientes.

![Configuración DNS en el Router](./images/router-config.png)

---

## 🛡️ 6. Comprobación y Gestión de Listas de Bloqueo

Una vez redirigido el tráfico, el panel mostrará las solicitudes filtradas y bloqueadas en tiempo real:

![Peticiones bloqueadas](./images/block-requests.png)

---

### 6.1. Añadir Listas Adicionales (*Adlists*)

Por defecto, Pi-hole incluye una lista estándar con miles de dominios conocidos. Es posible ampliar la protección incorporando listas comunitarias especializadas (como las del repositorio [StevenBlack/hosts](https://github.com/StevenBlack/hosts)):

1. Navega en el panel lateral a **Lists** (o **Adlists**).
2. Pega la URL de la lista en el campo superior y añade una descripción identificativa.
3. Haz clic en **Add**.

![Gestión de listas de Pi-hole](./images/list-pihole.png)

---

### 6.2. Actualización de la Gravedad (*Gravity Update*)

Cada vez que agregues o modifiques listas de bloqueo, es imprescindible compilar y actualizar la base de datos interna de Pi-hole:

1. Ve a **Tools > Update Gravity** en el menú lateral.
2. Haz clic en el botón **Update**.
3. Pi-hole descargará las listas, eliminará duplicados y regenerará el árbol de bloqueo.

![Actualizar gravedad en Pi-hole](./images/update-gravity.png)

---

## 🧪 7. Prácticas y Comprobación en Laboratorio

Para verificar el correcto funcionamiento desde la terminal de un cliente, ejecuta las siguientes pruebas:

```bash
# 1. Consulta de un dominio legítimo (debe devolver la IP pública real)
nslookup google.com <IP_PIHOLE>

# 2. Consulta de un dominio malicioso o de publicidad bloqueado (debe devolver 0.0.0.0 o NXDOMAIN)
nslookup doubleclick.net <IP_PIHOLE>

# 3. Prueba con dig (detallando el tiempo de respuesta y flags)
dig @<IP_PIHOLE> fls-na.amazon.com
```

---

### Agradecimientos.

Guia redactada por [Carlos Chacón](https://github.com/ChaconMoon) y [David Goméz](https://github.com/Tenvid) y revisada con Inteligencía Artificial.
