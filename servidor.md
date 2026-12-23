# El servidor doméstico: un mini PC para todo el año

Documento hermano del [README](README.md), que explica la red, Tailscale y SSH. Aquí va el
equipo que se queda encendido 24/7: qué compré, por qué esas decisiones, cómo está montado
y qué ha cambiado desde que lo encendí por primera vez.

Igual que el resto, en primera persona y con marcadores en vez de direcciones reales.

---

## 1. El equipo

Un **HP ProDesk 400 G4 Mini** de segunda mano: i5-8500T, 16 GB de RAM, NVMe de 256 GB.

Es el formato que buscaba: bajo consumo, silencioso y con sitio para dos discos. Lo que no
trae es fuente: la alimentación es un adaptador externo de **65 W (19,5 V / 3,33 A)** con
punta de **4,5 × 3,0 mm**, y hay unidades con punta de **7,4 × 5,0 mm**, así que hay que
mirar el conector antes de comprar el cargador.

Detalles que condicionan el diseño:

- **B360**, TPM 2.0, Secure Boot y dos ranuras SO-DIMM DDR4-2666 (hasta 32 GB).
- **Dos DisplayPort 1.2**, ni HDMI ni VGA: para instalarlo hace falta un monitor con DP o un
  adaptador.
- **Sin WiFi**: el módulo era opcional. Va por cable, que es lo que quería.
- Bahía de 2,5" además del M.2, para añadir un SSD SATA si algún día hace falta espacio.

Recepción: diagnóstico **F2**, BIOS **F10** y, antes de nada, comprobar que no haya
contraseña de administrador ni **Absolute Persistence** activo (si el vendedor lo dejó activo
y no se puede desactivar, el equipo puede borrarse en remoto). Después, disco a cero.

Con el equipo ya en casa, dos detalles de mantenimiento que valen la pena porque son baratos:
pila **CR2032** nueva (la original tenía el reloj en 2017 y eso rompe TLS, ver §7) y cambio de
pasta térmica y thermal pads. Con eso, el i5 se queda en **31–34 °C en reposo** y no pasa de
**54 °C** con los seis hilos al 100 %.

---

## 2. Por qué Debian y no Proxmox

Mi primer impulso fue Proxmox: virtualizar todo y tener máquinas separadas. Lo descarté por
tres motivos:

1. Un hipervisor necesita RAM para él y para cada VM; con 16 GB, los contenedores de Docker
   dan más servicios por euro.
2. Todo lo que quiero correr son servicios Linux: no hay nada que necesite una máquina
   entera para él.
3. Menos capas, menos cosas que actualizar y menos que se rompa un domingo.

Lo mismo con Home Assistant: no tengo dispositivos que lo justifiquen, y añadirlo «por si
acaso» es la forma más rápida de acabar con un sistema que no entiendes del todo.

Así que **Debian 13 + Docker**, y cada servicio en su contenedor.

### El disco

256 GB dan para mucho si no se guardan películas. En la práctica quedó así:

| Punto | Tamaño | Para qué |
|---|---|---|
| EFI | 1 GB | margen de sobra para actualizaciones del firmware |
| `/` | 50 GB | sistema y Docker; los datos van en `/srv` |
| `/srv` | el resto | mundo de Minecraft, copias y lo que vaya cayendo |
| swap | archivo de 12 GB | y encima **zram de 4 GB** con prioridad 100 |

El `zram` es lo que más se nota: comprime en RAM, así que el sistema no toca el disco cuando
empieza a apretar. `vm.swappiness = 10` y `vm.vfs_cache_pressure = 50` en
`/etc/sysctl.d/60-minecraft.conf`. Dejo unos 4 GB sin asignar por el over-provisioning del
SSD: es gratis y alarga la vida del disco.

---

## 3. Dónde va conectado

El reparto de la red está en el README (§2). Resumen del problema: el Livebox está en la
entrada, el Beryl en la habitación y el PC colgando del Beryl.

```
Livebox ── Ethernet ── Mesh (entrada) ── WiFi ── Mesh (habitación)
                                                     ├─ Ethernet ── Beryl ── Ethernet ── PC
                                                     └─ Ethernet ── <SERVIDOR>   ← aquí
```

Lo puse en el **segundo puerto LAN del nodo mesh de la habitación**:

- El primer cable fue prestado, mientras montaba el resto. Cuando llegó el definitivo, el
  equipo pasó de estar en la red del Beryl a la del Livebox: **la IP cambió y con ella dejó de
  funcionar el reenvío de puertos**. De ahí que al final no use DHCP.
- El PC y el servidor comparten el tramo Ethernet del Beryl: el tráfico entre ellos es local.
- Solo el tráfico del servidor hacia internet cruza el enlace inalámbrico entre los dos mesh.

**Dirección fija, no reserva DHCP.** Al principio puse una reserva en el router. Ya no sirve:
el DHCP de la casa lo lleva AdGuard, que corre **dentro de este mismo servidor**, así que al
arrancar no hay nadie que le dé IP (el huevo y la gallina, ver §7). Ahora va con `inet static`
en `/etc/network/interfaces`, y el rango que reparte AdGuard **empieza por encima** de esa
dirección para no dársela nunca a otro equipo.

---

## 4. El aislamiento, que es la parte difícil

La pregunta incómoda: si alguien consigue ejecutar código en el servidor, ¿puede llegar a mi
PC? Con la red plana, **sí**. Y eso no lo arregla el cortafuegos del router, porque NAT solo
filtra en el sentido contrario.

Lo que hay disponible:

- **Beryl MT3000** (OpenWrt, firmware 4.11): soporta VLANs de verdad. Red principal (VLAN 1,
  `<RED_BERYL>`), invitados (VLAN 9, 192.168.9.0/24) e IoT (VLAN 10, 192.168.10.0/24). El
  puerto LAN admite trunking (*modo VLAN: Standard* y lista de VLANs permitidas).
- **Livebox 6**: red WiFi de invitados, aislada de la red local. Pero es solo WiFi y su radio
  está apagada.

Ninguno de los dos sirve para un servidor **por cable**: el Beryl necesita una VLAN en un
puerto que no tiene libre, y el Livebox solo aísla a quien entra por WiFi.

Así que la contención baja al propio servidor, en dos capas:

- **`nftables`** con política `input drop`: solo entra SSH desde la red local, el 25565 del
  juego, y el DHCP/DNS que reparte AdGuard. El resto, cerrado por defecto.
- **`DOCKER-USER`** corta la salida del contenedor hacia `10/8`, `172.16/12`, `192.168/16` y
  `169.254/16`. Sale a internet, no entra en casa.

No detiene una fuga de contenedor con root en el host, pero sí el caso realista: un plugin o
el propio servidor ejecutando código ajeno.

Si algún día quiero que la barrera no dependa del servidor, la vía limpia es un switch
gestionado (~30–40 €) que permita hacer trunk con el Beryl y poner el servidor en su propia
VLAN. Está apuntado en los pendientes, sin prisa.

---

## 5. Qué corre de verdad

Lo que pensaba dejar y lo que ha acabado corriendo no coinciden del todo. Hoy:

| Servicio | Cómo | Para qué |
|---|---|---|
| **Minecraft** | contenedor `itzg/minecraft-server:java25`, Purpur | el motivo del proyecto |
| **AdGuard Home** | contenedor, red `host` | DNS de toda la casa **y servidor DHCP** |
| **cloudflared** | servicio del sistema | cuatro túneles: `adguard`, `console`, `map` y `ssh` |
| **consola web** | `mc-console` (Python + RCON), unidad systemd propia | mandar órdenes al servidor desde el navegador |
| **BlueMap** | plugin dentro del contenedor, puerto 8100 | el mapa del mundo |
| **Beszel** | contenedor + agente, puerto 8090 | métricas del servidor: CPU, RAM, disco, temperatura |
| **Vaultwarden** | contenedor, publicado con `tailscale serve` | mis contraseñas, **solo por Tailscale** |
| **SSH** | OpenSSH, solo clave | administración |

Minecraft va con **6 GB**, whitelist, `online-mode`, `VIEW_DISTANCE 8` y
`SIMULATION_DISTANCE 6`. AdGuard salió del Beryl al servidor: el Beryl lo traía de fábrica,
pero allí no podía filtrar a los invitados ni dar DHCP con reservas cómodas, y tenerlo aquí
me deja una sola lista de bloqueo para todo.

La consola y el mapa **no están expuestos a la red**: los dos escuchan en `127.0.0.1` del
servidor (`8787` y `8100`) y solo los alcanza el túnel. La consola es un script propio que habla
RCON contra el contenedor con una contraseña que vive en `/etc/minecraft/.env`, y tiene su propia
credencial HTTP, independiente de la del juego y de la del panel de AdGuard.

Vaultwarden sale por `https://<servidor>.<tailnet>.ts.net` con certificado de Let's Encrypt
emitido por Tailscale, así que **no hay ningún puerto abierto ni otro subdominio público**. El
panel de Beszel escucha en `8090` y solo se alcanza desde la red local.

Los que siguen aparcados: **Forgejo o Syncthing**. El vigilante propio ya está montado:
`vigia-mc` (Worker de Cloudflare) comprueba el 25565 y avisa por ntfy y Discord; UptimeRobot
sigue como vigilante externo. Descartados por hardware: Jellyfin
con películas (no hay disco ni GPU), Immich (necesita mucho espacio y CPU), Nextcloud con
Collabora, y cualquier cosa que pida GPU.

---

## 6. El juego, en concreto

- **Whitelist activa** (`white-list` y `enforce-whitelist`): sin ella, un servidor abierto se
  escanea en horas.
- **`online-mode`**: solo cuentas premium. Sin esto, cualquiera puede entrar con cualquier
  nick.
- **RCON activo pero en `127.0.0.1`**: se usa para congelar el mundo durante las copias y para
  la consola web. Nunca un 25575 abierto a internet.
- **Java 25, no 21.** Las versiones 26.x de Minecraft exigen Java 25; con la imagen `java21`
  el contenedor entra en bucle de reinicios y el log lo dice en una sola línea. Es el fallo más
  tonto y más difícil de ver que me he encontrado.
- **Flags de Aikar** (`USE_AIKAR_FLAGS=TRUE`): ajustan la basura y el reparto de memoria mejor
  que cualquier valor que ponga yo a mano.
- **Pregeneración con Chunky**: mundo, Nether y End generados antes de dejar entrar a nadie.
  Radio 2.500 en el mundo, que son ~96.000 chunks; el Nether va con radio 315 porque su escala
  es 1:8, y el End con 2.500 completos porque no tiene escala. A ~45 chunks por segundo, el
  mundo son unos 35 minutos.
- **BlueMap** para ver el mapa en el navegador, y una **consola web** propia (un script en
  Python que habla RCON y lee el `latest.log`) para no abrir un terminal cada vez.

### Los plugins, y por qué esos y no otros

Dieciséis jars instalados —quince plugins más la dependencia `item-nbt-api`—, todos con versión
publicada para 26.3. La regla que seguí fue **no instalar dos cosas que hagan lo mismo**, porque
cada plugin extra es una actualización más que vigilar y una forma más de romper el servidor.

| Plugin | Para qué |
|---|---|
| **LuckPerms** | permisos y grupos; los comandos de Mojang los gobierna el nivel de op |
| **TAB** | cabecera, pie y lista de jugadores con salud y ping |
| **HuskHomes** | casas, `/tpa`, `/back` y warps; por eso **no** hace falta EssentialsX |
| **AxGraves** | lápidas al morir, con lo que llevabas encima |
| **CustomJoinMessages** | los mensajes de entrada y salida, en castellano |
| **ViaVersion + ViaBackwards** | que entren clientes de versiones algo más viejas |
| **BetonQuest** | misiones y NPC con diálogo |
| **MiniMOTD** | el MOTD del servidor, con varias variantes y rotación |
| **Chunky** | pregeneración del terreno |
| **BlueMap** | el mapa web |
| **DiscordSRV** | puente con el Discord de casa: chat en los dos sentidos |
| **TreeChopper** | tala el árbol entero al romper un tronco **con hacha** |
| **Prism** | registro de bloques, contenedores y comandos para revertir griefing; llegó después, el 5 de diciembre, para tener auditoría mientras CoreProtect no publica para 26.3 |
| **HeadsChat** | la cabeza del jugador delante del mensaje en el chat; añadido el 5 de diciembre |

TreeChopper está en lugar de AutoTreeChop, que tiene más recorrido pero **no distingue el
hacha del pico**: su único ajuste es `require-tool`, un booleano que exige «llevar una
herramienta». TreeChopper exige hacha por diseño, no confunde una aldea con un árbol y
respeta los troncos colocados a mano. El precio es madurez: 2.700 descargas y cuatro días
de vida frente a las 122.000 y el año de AutoTreeChop. El jar viejo está guardado en
`plugins-desactivados/` por si hay que volver.

Dos detalles que cuestan caro si se hacen al revés:

- **ViaVersion avisa de que el protocolo de la 1.20.5 a la 1.21.4 es explotable**, así que esas
  ramas están bloqueadas en `block-versions`. Un cliente viejo que intente entrar recibe un
  mensaje en castellano en vez de un error raro.
- **El MOTD no es el de `server.properties`**: manda MiniMOTD. Si cambias uno y no el otro, ves
  el viejo. Y el contador de plazas también es suyo, con un `max-players` que trae 69 por
  defecto (una broma del plugin) y que conviene corregir.

### Dos datapacks, y el orden importa

**Terralith** y **Incendium** cambian la generación del mundo. Van en `world/datapacks/` y hay
que ponerlos **antes** de generar, porque el terreno que ya existe no se regenera: si se añaden
después, solo cambian los trozos nuevos y el mapa queda con una costura.

Eso obligó a crear un mundo nuevo y borrar el anterior, y a repetir la pregeneración. También
hubo que vaciar los datos atados al mundo viejo —las casas de HuskHomes y las lápidas de
AxGraves— y los renders del mapa, que si no seguían mostrando el terreno antiguo.

### El puente con Discord

**DiscordSRV** conecta el chat del juego con un canal del Discord de la cuadrilla: los mensajes
van y vienen en los dos sentidos, las entradas y salidas se publican como tarjetas, y el tema
del canal muestra el estado del servidor cada diez minutos.

Lo interesante no es el plugin, es el **permiso mínimo**. Al bot le dieron un rol con
Administrador y lo fui recortando hasta dejarlo en cinco permisos: ver canales, enviar
mensajes, leer historial, insertar enlaces y gestionar canales.

- **Insertar enlaces no es opcional**: las entradas y salidas son *embeds*, y sin ese permiso
  Discord rechaza el mensaje.
- **Gestionar canales** es lo que le deja escribir el tema del canal. Lo quité un rato para
  probar y el plugin escupe un error cada diez minutos: `ChannelTopicUpdaterRateInMinutes: 0`
  **no** desactiva el actualizador, porque Discord lo fuerza a un mínimo de diez minutos.

Los comandos de administración desde Discord van por un canal aparte, con una lista blanca
(`say`, `tps`, `lag`, `list`) y una lista negra (`op`, `deop`, `execute`) que no se puede
saltar.

Ese mundo pregenerado ocupa **1,2 GB**: 745 MB el overworld, 445 MB el End y 19 MB el Nether.
Y ojo con las rutas: **Paper 26.x ya no usa `world_nether/` ni `world_the_end/`** en la raíz.
Ahora todo cuelga de `world/dimensions/minecraft/{overworld,the_nether,the_end}`.

Acceso para los amigos: escriben `mc.<dominio>` y entran. Nada de descargas, nada de inicios
de sesión. El registro DNS es **«DNS only»** (nube gris) porque el tráfico del juego no puede
pasar por el proxy de Cloudflare; el nombre se mantiene al día con un script de DDNS que
consulta la IP pública y actualiza el registro A.

---

## 7. DNS y DHCP: la mudanza que más guerra dio

Quería filtrar publicidad en toda la casa, no solo en los aparatos donde me acuerdo de
instalar un bloqueador. El plan parecía simple: poner AdGuard de DNS. El problema es que el
**Livebox no deja cambiar los DNS** que reparte por DHCP: los campos son del operador y están
en gris.

La única salida era que AdGuard **también fuera el servidor DHCP**, porque el que reparte las
direcciones es el que dice qué DNS usar. Y ahí empezó lo interesante:

- **El huevo y la gallina.** Al pasar el DHCP a AdGuard, apagué el del router. La primera vez
  que reinicié el servidor se quedó sin red: pedía IP por DHCP y el único DHCP de la casa era
  él mismo. Se arregla con dirección fija, y es lo que hay ahora.
- **El cortafuegos importa, y el orden también.** La regla de DHCP tiene que ir **antes** de
  `ct state invalid drop`, porque las peticiones DHCP salen de `0.0.0.0` y el seguimiento de
  conexiones las marca como inválidas. Si la regla va detrás, no llega ni una: el contador
  marca cero paquetes y parece que AdGuard no contesta.
- **Sin abrir el 53 no hay internet.** Con el DHCP funcionando pero el DNS cerrado, los
  aparatos cogían IP y no navegaban. Parece obvio y me costó media hora.
- **El rango se planifica.** AdGuard reparte por encima de la IP fija del servidor, y las
  cuatro direcciones que importan (servidor, router, los dos nodos mesh) van con reserva por
  MAC.
- **El AdGuard del Beryl sigue instalado pero apagado.** Dos servidores DNS peleándose por el
  mismo puerto no es una buena idea; el del Beryl queda como plan B si el mini PC no arranca.

**Lo que se pierde y conviene saber:** AdGuard **no puede anunciar un DNS secundario**, solo a
sí mismo. Si el servidor se cae, la casa se queda sin DNS hasta que vuelva. La vuelta atrás es
reactivar el DHCP del Livebox, que es un minuto.

Y un detalle del Beryl que me llevó una tarde: para **apagar la radio de 2,4 GHz** no basta
con `uci set wireless.<radio>.disabled=1`. Hay dos capas (radio e interfaz), el `wifi reload`
lo aplica en caliente pero **no sobrevive al reinicio**, y el `BssidNum` del perfil del driver
lo reescribe un script de arranque contando interfaces. Además, el panel web de GL.iNet sigue
mostrando el interruptor en verde aunque la radio esté apagada: **el panel no es de fiar**.

---

## 8. Copias: tres capas y una prueba

Una copia en el mismo disco no protege de un fallo del disco, y una copia que nunca se ha
restaurado no es una copia. Así que hay tres capas y una prueba:

| Capa | Cuándo | Dónde | Cómo |
|---|---|---|---|
| 1. Mundo | diaria, 04:30 | mismo servidor | `tar --zstd` con el mundo congelado |
| 2. Mundo + configuración + bóveda | diaria, 04:30 | **SSD externo USB** | copia con **sha256 comprobado** |
| 3. Mundo + configuración + bóveda | diaria, 20:00 | mi PC | `tar` por SSH, tirado por el PC |
| 4. Configuración y bóveda | semanal, domingo | **Cloudflare R2**, cifrado con GPG | el mundo completo, el día 1 de cada mes |
| 5. Configuración suelta | cuando cambia | PC y servidor | GPG simétrico AES-256 |

Detalles que aprendí a base de romperlo:

- **Congelar el mundo antes de copiar**: `save-off`, `save-all flush`, copiar, `save-on`. Si
  el `tar` falla a mitad y no hay `trap` que descongele, el mundo se queda **sin guardar**
  hasta que alguien se dé cuenta. Me pasó: el mundo llevaba horas con el guardado pausado
  porque `tar` se quejó de que no existía `world_nether` (un mundo recién creado no lo tiene
  hasta que alguien entra). Ahora el script empaqueta **solo lo que existe**.
- **La rotación se cuenta en ficheros, no en días.** Siete copias locales, treinta en el PC.
- **La copia de la configuración va cifrada** porque lleva `sshd_config`, el cortafuegos y las
  claves públicas. Verificar el hash **del contenido** (no del archivo cifrado) es lo que
  demuestra que el descifrado es correcto.
- **La copia se tira desde el PC, no se empuja desde el servidor.** El PC tiene la clave para
  entrar; el servidor no puede entrar en el PC. Menos superficie.
- **La clave de las copias no tiene passphrase** porque corre sola, así que está restringida
  en el servidor: `from=` de la red local, sin reenvío de agente, sin puerto y con un
  `command=` que solo deja ejecutar el `tar` exacto. Cualquier otra orden responde «orden no
  permitida».

### El SSD externo y la trampa del conector

El SSD es una caja USB con un NVMe dentro, formateada en ext4 y montada en `/mnt/copias` con
`x-systemd.automount`, para que no importe si está enchufado o no al arrancar. La copia de las
04:30 se hace al disco interno y, si el SSD está montado, se replica comprobando el **sha256 de
las dos copias**. Verificadas las dos, la del SSD es la buena.

Me costó media tarde descubrir por qué iba a **16 MB/s** cuando el disco es de 10 Gbps: el
adaptador de USB-C a USB-A del pack **solo cablea una de las dos caras del conector**. Como
USB-C es simétrico para la alimentación y para USB 2.0, con el conector girado al revés
funciona perfectamente… a 480 Mbps y sin ningún error que lo delate. Girado, negocia 10 Gbps y
la copia pasa de 47 segundos a 10, comprimir el mundo incluido. Si algún día vuelve a ir lento,
lo primero es girar el conector.

### La copia que sale de casa

La cuarta capa es **Cloudflare R2**: 10 GB gratis, sin coste de salida. Un script cifra con GPG
y sube dos paquetes con nombres fijos que rotan por huecos, para no tener que listar el bucket
(la CLI de Wrangler no tiene `list`):

- `pequena`, cada domingo: bóveda y configuración, menos de 1 MB.
- `grande`, el día 1 de cada mes: el mundo partido en trozos de 250 MB, porque Wrangler no sube
  ficheros de más de 300 MB.

Después de subir, **vuelve a bajarlo y compara el sha256**, y descifra para contar los ficheros.
Una copia que no se ha leído de vuelta no es una copia.

Lo que aprendí aquí: `wrangler r2 object put` **sin `--remote` escribe en una simulación local**.
Dice «Upload complete», deja el fichero en `.wrangler/state` y parece que ha funcionado. Estuve
un rato creyendo que tenía copias en la nube que solo existían en mi disco.

---

## 9. Endurecer el servidor, sin volverse loco

La regla que seguí: cada cosa que quito es una cosa que no hay que actualizar y que no puede
fallar.

- **`sshd`**: solo clave, sin contraseña, sin login de root, sin teclado interactivo, sin
  reenvío X11.
- **Sin grupo `docker`.** Pertenecer a `docker` es ser root de facto, así que el usuario sacó
  el grupo y el compose vive en `/etc/minecraft` (root, 600). Para operar hay siete
  envoltorios en `/usr/local/sbin` (`mc-status`, `mc-up`, `mc-down`, `mc-restart`, `mc-logs`,
  `mc-rcon`, `mc-backup`) y una regla de `sudoers` que solo permite esos. Se pierde comodidad
  y se gana que un script mío no pueda tocar el Docker del sistema.
- **Fuera lo que nadie usa**: CUPS, Avahi, ModemManager y el reenvío X11. Un servidor sin
  escritorio no necesita ninguno.
- **Actualizaciones automáticas** de seguridad, con `Automatic-Reboot "false"`: prefiero
  reiniciar yo a que se reinicie con gente jugando.
- **Tope al diario de systemd** (`SystemMaxUse=200M`), que si no crece hasta llenar el disco.

---

## 10. Acceso remoto: túneles y una lección sobre certificados

El SSH y el juego van por su sitio, pero para el **panel de AdGuard**, la **consola** y el
**mapa** quería HTTPS de verdad y no abrir puertos. La respuesta fue **Cloudflare Tunnel** con
**Access** delante: cada servicio se publica como `<nombre>.<dominio>`, y antes de llegar a
él, Cloudflare pide login y comprueba que el correo que entra está en la política.

Los cuatro que hay hoy, todos con Access por delante:

| Nombre | Va a |
|---|---|
| `adguard.<dominio>` | panel de AdGuard, por HTTPS en la LAN |
| `console.<dominio>` | consola web, en `127.0.0.1:8787` |
| `map.<dominio>` | BlueMap, en `127.0.0.1:8100` |
| `ssh.<dominio>` | SSH al portátil, no al servidor |

El origen del panel va con el certificado de la CA propia, así que el túnel lo llama con
`noTLSVerify`: prefiere no verificar el origen a llevar la CA dentro del contenedor.

Dos cosas que aprendí por el camino:

- **Autofirmado no vale para todo.** Monté una CA propia y el certificado funcionaba en Linux
  (con `update-ca-trust` en el portátil), pero **Chrome y Brave en Android siguen sin
  aceptarlo** aunque instales la CA como de usuario. Si el objetivo es entrar desde el móvil,
  autofirmado no es el camino.
- **El botón «Sign in with Cloudflare» no es un formulario de correo.** Solo deja pasar a
  **miembros de la cuenta** de Cloudflare. Si en la política pones un correo que no es
  miembro, te corta con «sign-in is restricted to members of the account» aunque la política
  lo permita. La solución fue permitir los dos correos que uso y entrar con el que sí es
  miembro.

**Y una tercera, sobre credenciales:** la web y el Worker del formulario se despliegan con la
sesión OAuth de Wrangler, no con un token. En el disco solo queda un token de Cloudflare acotado
a **purgar la caché de una zona**, con caducidad. El anterior tenía permiso de Workers en toda la
cuenta, y eso no se puede acotar a un script concreto: en Workers, o entras a la cuenta entera o
no entras.

---

## 11. El segundo servidor: una torre de reserva

Con el mini PC en marcha apareció una torre vieja (Gigabyte H61, Pentium G620, 2 GB) y le di
un papel muy concreto: **reserva apagada**. Enchufada, con Wake-on-LAN y una revisión mensual.
No aloja servicios, no hace copias de producción y no se enciende sola.

Lo que sí tiene, porque es lo que la hace útil el día que el mini PC no arranque: Debian
mínimo, `nftables`, health check propio, `smartd` con pruebas manuales (corta al mes, larga al
trimestre) y una copia cifrada de su configuración en dos sitios distintos. Su disco tiene
**12.600 horas** y cuatro errores de lectura históricos: sirve de reserva, no de almacén.

---

## 12. Lo que aprendí montándolo

- **El puerto del router es lo fácil; lo difícil es el aislamiento.** Abrir el 25565 son
  cinco minutos. Decidir qué puede hacer un atacante una vez dentro es la conversación de
  verdad.
- **El reloj importa más de lo que parece.** Con la pila gastada, el sistema arrancó en 2017 y
  todas las descargas fallaban con `CertificateNotYetValidException`. El servidor llevaba 41
  reinicios y el log solo hablaba de certificados.
- **El orden de las reglas del cortafuegos es la mitad del trabajo.** La misma regla que
  funciona arriba no hace nada tres líneas más abajo.
- **Un servicio que depende de sí mismo no arranca.** DHCP en el mismo equipo que lo pide es
  el ejemplo perfecto, y la solución (IP fija) es más simple que cualquier apaño.
- **El firmware del Beryl no expone el canal 149** aunque sea legal en España: el rango que
  ofrece llega hasta el 128. El canal 100 funciona bien mientras no haya radares.
- **Documenta lo que compruebas, no lo que supones.** La mitad de los sustos de este montaje
  venían de dar por hecho un estado («el contenedor está arriba», «la copia existe») que no
  era cierto. Un `healthcheck`, un `sha256sum` y un `systemctl --failed` cuestan segundos y
  ahorran tardes.
