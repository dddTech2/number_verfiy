# WhatsApp Number Validator

Herramienta de linea de comandos que verifica si una lista de numeros telefonicos estan registrados en WhatsApp. Los numeros validos se guardan en un archivo de salida.

Basado en [whatsapp-web.js](https://github.com/pedroslopez/whatsapp-web.js).

## Caracteristicas

- Lee numeros telefonicos desde `numbers.txt`
- Verifica cada numero contra la API de WhatsApp Web
- Guarda los numeros validos en `whatsapp-numbers.txt`
- Autenticacion via codigo QR en terminal
- Sesion persistente con `LocalAuth` (no necesitas escanear QR cada vez)
- Configurado para ejecucion headless en servidor Linux

## Requisitos

- [Node.js](https://nodejs.org/) (v16 o superior)
- Google Chrome instalado en `/usr/bin/google-chrome`

## Instalacion

```bash
git clone https://github.com/dddTech2/number_verfiy.git
cd number_verfiy
npm install
```

## Uso

1. Crea un archivo `numbers.txt` con los numeros a verificar (uno por linea), incluyendo el codigo de pais sin el signo `+`:

```
573001234567
573009876543
14155552671
```

2. Ejecuta el script:

```bash
node index.js
```

3. Escanea el codigo QR que aparece en la terminal con tu app de WhatsApp (solo la primera vez).

4. Los numeros registrados en WhatsApp se guardaran en `whatsapp-numbers.txt`.

## Ejemplo de salida

```
Initializing client...
Scan this QR code with your WhatsApp to log in:
[QR CODE]
Client is ready!
Checking 3 numbers...
573001234567 is on WhatsApp.
573009876543 is NOT on WhatsApp.
14155552671 is on WhatsApp.
Saved 2 WhatsApp numbers to whatsapp-numbers.txt
```

## Estructura del proyecto

```
.
├── index.js              # Script principal
├── numbers.txt           # Numeros a verificar (entrada)
├── whatsapp-numbers.txt  # Numeros validos (salida)
├── package.json
├── .gitignore
└── .wwebjs_auth/         # Sesion de WhatsApp (ignorado por git)
```

## Notas

- Tu cuenta de WhatsApp debe estar activa y con acceso a internet.
- La sesion se almacena localmente en `.wwebjs_auth/` para no tener que escanear el QR en cada ejecucion.
- Los archivos `numbers.txt`, `whatsapp-numbers.txt`, `node_modules/` y `.wwebjs_*` estan excluidos del repositorio via `.gitignore`.

## Dependencias

- [whatsapp-web.js](https://www.npmjs.com/package/whatsapp-web.js) - Cliente de WhatsApp Web
- [qrcode-terminal](https://www.npmjs.com/package/qrcode-terminal) - Generacion de QR en terminal
- [puppeteer](https://www.npmjs.com/package/puppeteer) - Automatizacion del navegador

## Creditos

Proyecto original: [Ninja-Yubaraj/Whatsapp-Number-Validator](https://github.com/Ninja-Yubaraj/Whatsapp-Number-Validator)

## Licencia

ISC
