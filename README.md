<p align="center"><img src="icon.png" width="112" alt="Centinela"></p>

<h1 align="center">Centinela</h1>

<p align="center">Escudo personal para Android contra enlaces y archivos sospechosos.<br>
Aquí se publican únicamente los binarios firmados.</p>

## Instalar

1. Desde el teléfono, abre la **[última versión](https://github.com/ruben-qa/centinela-releases/releases/latest)**
   y descarga `centinela.apk`.
2. Ábrelo. Si Android lo pide, permite *Instalar apps desconocidas* para tu navegador o gestor de archivos.
3. Listo. La propia app avisa cuando hay una versión nueva y la instala encima conservando tus datos.

Requiere Android 7.0 o superior (procesadores ARM de 32 o 64 bits).

## Verificar la descarga

Cada versión incluye `SHA256SUMS` y `version.json`. Todas las versiones están firmadas con el mismo certificado:

```
SHA-256: 8F:C4:7D:B5:CD:CC:E5:0F:43:3F:EE:A0:76:CF:00:E6:7B:16:04:22:23:FB:48:73:BF:C4:A3:99:99:0F:A4:D4
```

Compruébalo con `apksigner verify --print-certs centinela.apk`. La app solo acepta actualizaciones firmadas con este
certificado y cuya huella SHA-256 coincida con la publicada.

## Qué hace

- **Enlaces**: detecta registradores de IP (Grabify, IPLogger y dominios camuflados), phishing, homógrafos,
  suplantación de marcas y acortadores. Visita el enlace **por Tor integrado**: quien te lo envió solo ve una IP de
  Tor, nunca la tuya. Consulta VirusTotal, urlscan.io, URLhaus y la antigüedad del dominio.
- **Archivos**: inspecciona APK, PDF, Office, imágenes, comprimidos y ejecutables **sin abrirlos ni ejecutarlos**:
  permisos peligrosos, JavaScript oculto, macros, acciones automáticas, enlaces ocultos y extensiones engañosas.
- **Navegador aislado**: todo por Tor, sin WebRTC, sin acceso a tus archivos, sin descargas automáticas y borrado
  total al cerrar. Si Tor se cae, la navegación se bloquea en lugar de usar tu conexión real.
- Se integra en los menús **Compartir** y **Abrir con** de Android.

## Permisos

| Permiso | Para qué |
|---|---|
| Internet y estado de red | Visitar enlaces por Tor y consultar servicios de reputación |
| Instalar paquetes | Solo para instalar sus propias actualizaciones verificadas |

No pide contactos, SMS, ubicación, cámara, micrófono ni acceso al almacenamiento: los archivos llegan uno a uno por el
selector del sistema o el menú *Compartir* y se copian a una cuarentena privada.

## Privacidad

- Nada se envía a servidores propios: no hay cuenta, ni analíticas, ni anuncios.
- Las claves de VirusTotal, urlscan.io y abuse.ch son tuyas y se guardan cifradas en el teléfono.
- El historial y la cuarentena no se incluyen en copias de seguridad.

<sub>Incluye Tor (tor-android, BSD-3) y la tipografía Inter (SIL OFL 1.1).</sub>
