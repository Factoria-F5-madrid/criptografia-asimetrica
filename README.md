![cifradoasimetrico](https://jorgebenitezlopez.com/tiddlywiki/pro/portadaciberseguridad.jpg)

# Bases de Seguridad en la Web
<br>
<br>
<br>
<br>

## 📋 Índice

- [Introducción](#introducción)

1. [Conceptos Fundamentales](#1-conceptos-fundamentales)
   - [Función Hash](#-función-hash)
     - [Ejemplos prácticos (Python y Node.js)](#ejemplos-prácticos)
   - [Criptografía Asimétrica vs Simétrica](#-criptografía-asimétrica-vs-criptografía-simétrica)
   - [Certificado Digital](#-certificado-digital)
2. [Aplicaciones Prácticas](#2-aplicaciones-prácticas-de-estos-conceptos)
   - [Contraseñas en Base de Datos](#-contraseñas-en-base-de-datos)
   - [SSH (Secure Shell)](#-ssh-secure-shell)
   - [HTTPS (HTTP Secure)](#-https-http-secure)
   - [Tokens JWT](#-tokens-jwt-json-web-tokens)
     - [Ejemplo práctico: fuerza bruta de un JWT](bruteForceJWT/README.md)
3. [Reto Práctico](#3-reto-práctico)
   - [Reto de cifrado con GPG](cifrarmensaje/README.md)
4. [Información Adicional](#4-información-adicional)
   - [Diferencias entre GPG y OpenSSL](#-diferencias-entre-gpg-y-openssl)
   - [Generar claves PEM con OpenSSL](#-generar-claves-pem-con-openssl)
   - [Recursos Adicionales](#-recursos-adicionales)

- [Conclusión](#conclusión)

<br>
<br>
<br>
<br>

## Introducción

Cambiar las contraseñas con regularidad, usar un gestor de contraseñas o activar la verificación en dos pasos son buenas prácticas, pero son solo la superficie de la seguridad digital. Este documento va un paso más allá: explora los **fundamentos de la criptografía** —el cifrado simétrico y asimétrico y las funciones hash— para entender *por qué* funcionan esas recomendaciones y cómo se aplican en el mundo real.

Comprenderemos la diferencia entre cifrado simétrico y asimétrico, qué es una función hash y cómo todo ello sustenta la seguridad de contraseñas, SSH, HTTPS y los tokens JWT.

> [!TIP]
> 🎯 ¿Cuál es el objetivo principal de la criptografía en seguridad digital?
> - 🔵 1. Hacer que los datos sean más rápidos de procesar
> - 🔴 2. Proteger la confidencialidad, integridad y autenticidad de la información
> - 🟢 3. Reducir el tamaño de los archivos
> - 🟡 4. Hacer que los datos sean más fáciles de compartir

<br>
<br>
<br>
<br>

## 1. Conceptos Fundamentales

### 🔐 Función Hash

Una función hash es un algoritmo matemático que convierte datos de entrada de cualquier tamaño en una cadena de texto de longitud fija. Es un proceso **unidireccional** - no se puede revertir para obtener los datos originales.

**Características principales:**
- **Determinista**: La misma entrada siempre produce la misma salida
- **Unidireccional**: No se puede revertir el proceso (Hay pérdida de información)
- **Resistente a colisiones**: Es muy difícil encontrar dos entradas que produzcan el mismo hash
- **Efecto avalancha**: Un pequeño cambio en la entrada produce un hash completamente diferente

**Ejemplos de algoritmos hash:**
- SHA-256 (Secure Hash Algorithm 256-bit). Una huella digital de 256 bits (32 bytes), representada habitualmente mediante 64 caracteres hexadecimales.
- bcrypt - Especializado para contraseñas. Bcrypt combina tres elementos: la contraseña, un valor aleatorio denominado salt y un factor de coste computacional.

**Aplicaciones:**
- Almacenamiento seguro de contraseñas
- Verificación de integridad de archivos
- Firmas digitales
- Blockchain y criptomonedas

**Herramienta online para experimentar:** https://emn178.github.io/online-tools/sha256.html

#### **Ejemplos Prácticos:**

**Python:**
```python
import hashlib

# Hash SHA-256
texto = "Hola mundo"
hash_sha256 = hashlib.sha256(texto.encode('utf-8')).hexdigest()
print(f"SHA-256: {hash_sha256}")
```

**Node.js:**
```javascript
const crypto = require('crypto');

// Hash SHA-256
const texto = "Hola mundo";
const hashSha256 = crypto.createHash('sha256').update(texto).digest('hex');
console.log(`SHA-256: ${hashSha256}`);
```

> [!TIP]
> 🔐 ¿Cuál es la característica más importante de una función hash criptográfica?
> - 🔵 1. Permite revertir el proceso para obtener los datos originales
> - 🔴 2. Es unidireccional y no se puede revertir
> - 🟢 3. Siempre produce una salida de longitud variable
> - 🟡 4. Solo funciona con datos de texto plano

<br>
<br>
<br>
<br>

### 🔑 Criptografía Asimétrica vs Criptografía Simétrica

#### **Criptografía Simétrica:**
- **Usa una sola clave** para cifrar y descifrar datos
- **Ejemplos actuales:** AES-GCM y ChaCha20-Poly1305, que proporcionan cifrado autenticado
- **Ventajas:** Más rápida y eficiente
- **Desventajas:** Requiere compartir la clave de forma segura
- **Uso típico:** Cifrado de archivos

#### **Criptografía Asimétrica:**
La criptografía asimétrica utiliza un par de claves matemáticamente relacionadas:

*   **Clave pública:** Puede compartirse libremente y se usa para cifrar datos o verificar firmas digitales.
*   **Clave privada:** Se mantiene en secreto y se usa para descifrar datos cifrados con la clave pública o para firmar digitalmente.

**Ventajas sobre la criptografía simétrica:**
- La clave privada nunca se transmite
- Mayor seguridad contra interceptación
- Permite autenticación sin revelar secretos
- No requiere un canal seguro para intercambiar claves

**Desventajas:**
- Más lenta que la criptografía simétrica
- Requiere más recursos computacionales

#### **Criptografía Híbrida (Mejor de ambos mundos):**
En la práctica, se suele combinar ambos tipos:
1. **Criptografía asimétrica** para intercambiar una clave simétrica de forma segura
2. **Criptografía simétrica** para cifrar los datos reales (más rápido)

| Característica | Criptografía Simétrica | Criptografía Asimétrica |
| :------------ | :------------------ | :------------------ |
| Número de claves | 1 (compartida) | 2 (pública + privada) |
| Velocidad | Alta | Media |
| Seguridad | Alta (si la clave está protegida y es larga) | Muy alta |
| Intercambio seguro | Requiere canal seguro | No requiere |
| Usabilidad | Moderada | Requiere software especializado |

![cifradoasimetrico](https://jorgebenitezlopez.com/tiddlywiki/pro/cifradoasimetrico.jpg)

> [!TIP]
> 🔑 ¿Cuál es la principal diferencia entre criptografía simétrica y asimétrica?
> - 🔵 1. La simétrica usa una sola clave, la asimétrica usa un par de claves
> - 🔴 2. La asimétrica es más rápida que la simétrica
> - 🟢 3. La simétrica es más segura que la asimétrica
> - 🟡 4. Ambas requieren compartir la clave de forma segura

<br>
<br>
<br>
<br>

### 🏛️ Certificado Digital

Un certificado digital vincula una clave pública con un nombre de dominio o una identidad, y está firmado por una Autoridad de Certificación (CA). La CA valida los datos según el tipo de certificado:

* **DV (Domain Validation):** comprueba el control del solicitante sobre el dominio; no confirma por sí solo la identidad de una empresa.
* **OV (Organization Validation) y EV (Extended Validation):** incluyen comprobaciones adicionales de la organización, según las políticas de validación aplicables.

El certificado contiene la clave pública, el nombre validado y la firma de la CA, entre otros datos. Ningún nivel de validación garantiza que el sitio sea seguro o que su contenido sea legítimo.

**Ya tenemos los tres pilares de la seguridad digital:**

* 🔐 **Confidencialidad**: La criptografía simétrica y asimétrica garantizan el **secreto** de la información. Romper el cifrado de un archivo con clave pública y privada es computacionalmente imposible sin acceder a las claves.

* 🚫 **No repudio**: Una persona no puede negar haber realizado una acción, como firmar un documento o enviar un mensaje, ya que el certificado está asociado a una persona específica. Es como una identificación digital verificada por una autoridad.

* ✅ **Integridad**: Las funciones hash garantizan que los datos no han sido alterados durante la transmisión. Por ejemplo, al descargar un archivo, puedes verificar su hash para asegurarte de que no ha sido modificado.

> [!TIP]
> 🏛️ ¿Qué garantiza un certificado digital emitido por una Autoridad de Certificación?
> - 🔵 1. Que el contenido del certificado es confidencial
> - 🔴 2. Que la clave pública pertenece realmente a la identidad declarada
> - 🟢 3. Que el certificado nunca expirará
> - 🟡 4. Que el propietario puede usar cualquier clave privada

<br>
<br>
<br>
<br>

## 2. Aplicaciones Prácticas de estos Conceptos

### 💾 Contraseñas en Base de Datos

**Problema:** Almacenar contraseñas en texto plano es un riesgo de seguridad crítico.

**Solución:** Usar una función de derivación de claves diseñada para contraseñas, como bcrypt o Argon2id, y almacenar el hash resultante.

```sql
-- ❌ INCORRECTO - Nunca almacenar contraseñas en texto plano
INSERT INTO users (username, password) VALUES ('usuario', 'miContraseña123');

-- ✅ Guardar el hash generado por bcrypt o Argon2id en la aplicación
INSERT INTO users (username, password_hash) VALUES ('usuario', :hash_generado);
```

Por ejemplo, en PHP:

```php
$hash = password_hash('miContraseña123', PASSWORD_BCRYPT);
```

Ver base de datos

![Captura de la tabla de usuarios en la base de datos](assets/password-hashes.png)

**Proceso de verificación:**
1. Usuario introduce contraseña
2. Sistema recupera el hash almacenado
3. Verifica la contraseña introducida con la función correspondiente, por ejemplo `password_verify()` en PHP
4. Si la verificación es correcta, autenticación exitosa

Funciones como bcrypt y Argon2id generan y gestionan un salt aleatorio para cada contraseña. El salt hace que contraseñas iguales produzcan hashes distintos y dificulta el uso de tablas precalculadas; el coste computacional contra intentos por fuerza bruta lo aporta el factor de coste de la función, no el salt por sí solo.

**¿Dónde se guarda el salt?** En el resultado de bcrypt, junto con el coste y el hash, dentro de la misma cadena que se guarda en `password_hash`. Por ejemplo, su estructura es:

```text
$2y$12$[22 caracteres de salt][31 caracteres de hash]
```

> [!TIP]
> 💾 ¿Por qué es peligroso almacenar contraseñas en texto plano en una base de datos?
> - 🔵 1. Porque ocupan demasiado espacio de almacenamiento
> - 🔴 2. Porque si alguien accede a la base de datos, puede ver todas las contraseñas
> - 🟢 3. Porque las contraseñas se corrompen fácilmente
> - 🟡 4. Porque es más lento procesar texto plano

<br>
<br>
<br>
<br>

### 🖥️ SSH (Secure Shell)

SSH proporciona acceso seguro a servidores remotos usando **dos métodos de autenticación**:

#### **1. Autenticación por Contraseña:**
```bash
ssh usuario@servidor
# Te pide la contraseña del usuario en el servidor
```

#### **2. Autenticación por Claves (Recomendado):**
```bash
ssh -i /ruta/a/tu/clave_privada usuario@servidor
# No requiere contraseña, más seguro
```

**Ventajas de usar claves SSH:**
- ✅ No se transmiten contraseñas por la red
- ✅ Más resistente a ataques de fuerza bruta
- ✅ Permite automatización sin contraseñas
- ✅ Más seguro para acceso remoto

**Instalación de OpenSSH:**
```bash
# Linux
sudo apt update
sudo apt install openssh-client

# macOS
brew install openssh

# Windows (verificado)
ssh-keygen
```

**Generar par de claves SSH:**
```bash
ssh-keygen -t ed25519 -C "tu_email@example.com"
```

**Estructura del directorio SSH:**
```bash
ls -l ~/.ssh/
# Contiene:
# - Claves privadas: id_rsa, id_ed25519, etc.
# - Claves públicas: id_rsa.pub, id_ed25519.pub, etc.
# - Archivos de configuración: config, known_hosts, etc.
```

**Proceso de autenticación con claves:**
1. Cliente genera par de claves SSH
2. Clave pública se añade al servidor (`~/.ssh/authorized_keys`)
3. Conexión se autentica mediante verificación criptográfica
4. No se transmiten contraseñas por la red

> [!TIP]
> 🖥️ ¿Cuál es la principal ventaja de SSH con claves sobre SSH con contraseña?
> - 🔵 Es más rápido que usar contraseñas
> - 🔴 No requiere transmitir contraseñas por la red
> - 🟢 Es más fácil de configurar
> - 🟡 Permite acceder a más servidores simultáneamente

<br>
<br>
<br>
<br>

### 🔒 HTTPS (HTTP Secure)

HTTPS utiliza certificados SSL/TLS para cifrar la comunicación entre cliente y servidor.

**Proceso de SSL/TLS:**
1. Cliente solicita conexión HTTPS
2. Servidor envía su certificado digital (clave pública)
3. Cliente verifica la autenticidad del certificado. Depende de la autoridad certificadora. (Hay de pago y gratuitas)
4. Se establece una clave simétrica para cifrar la sesión
5. Toda la comunicación posterior está cifrada

**Verificar certificados en el navegador:**
- Hacer clic en el candado en la barra de direcciones
- Ver detalles del certificado
- Comprobar la autoridad certificadora

**⚠️ Importante:** HTTPS no garantiza seguridad total por sí solo. Un sitio de phishing también puede tener un certificado válido. DV comprueba el control del dominio; OV y EV incluyen comprobaciones adicionales de la organización, pero no garantizan que el sitio sea legítimo o inocuo. El precio del certificado depende del proveedor y de los servicios incluidos, y no es una medida directa de seguridad; existen certificados DV gratuitos.

![Comparación de los certificados HTTPS de dos sitios web](assets/certificate-comparison.png)

> [!TIP]
> 🔒 ¿Qué garantiza HTTPS en una comunicación web?
> - 🔵 1. Que el sitio web es completamente seguro contra todos los ataques
> - 🔴 2. Que la comunicación entre cliente y servidor está cifrada
> - 🟢 3. Que el servidor nunca puede ser hackeado
> - 🟡 4. Que el usuario es anónimo

<br>
<br>
<br>
<br>

### 🎫 Tokens JWT (JSON Web Tokens)

Los tokens JWT son un estándar para transmitir información de forma segura entre partes. En lugar de enviar usuario y contraseña en cada petición, te autenticas una vez y recibes un token. En las siguientes peticiones solo envías el token.

**Estructura de un JWT:**
```
header.payload.signature
```

**⚠️ Importante:** En un JWT firmado (JWS), el header y el payload están codificados en Base64URL, no cifrados; cualquiera que tenga el token puede leerlos. La firma permite detectar modificaciones y verificar que se generó con la clave correspondiente. La entrada firmada es `Base64URL(header) + "." + Base64URL(payload)` y el algoritmo del header determina cómo se calcula la firma.

**El salt de la contraseña no va en el JWT:** se guarda con el hash de la contraseña en la base de datos. La firma del token usa una clave de firma, no ese salt.

**Herramienta para analizar JWT:** https://www.jwt.io/ (Ve el contenido del token)

**Ejemplo de token JWT:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NzEyNjRhNWUyYzQ0MGM1ZDJhNjc4ZjIiLCJ1c2VybmFtZSI6Im1hdXJvODciLCJlbWFpbCI6Im1hdUBnbWFpbC5jb20iLCJpYXQiOjE3MjkyNTg2Nzh9.EholRD6IFwhW8XZxBhTzvqVqTzqindKqJUbPmVU7M34
```

Secreto de firma débil usado en el ejemplo: `123456789` (recuperado con el programa en JS del repositorio).

**Algoritmos de firma:**

1. **HS256 (HMAC usando SHA-256)**: Firma simétrica
   - Usa el mismo secreto para firmar y verificar
   - El secreto debe ser aleatorio y tener alta entropía

2. **RS256 (RSASSA-PKCS1-v1_5 usando SHA-256)**: Firma asimétrica
   - Firma con la clave privada y verifica con la clave pública
   - Permite distribuir la clave pública sin compartir la clave privada
   - Es una firma, no un algoritmo de cifrado

**Vulnerabilidades:**
- **Fuerza bruta**: Si la clave secreta es débil. Si capturas el token puedes ir haciendo pruebas hasta conseguir la clave
- **Exposición de tokens**: Si se interceptan en tránsito

**⚠️ Importante:** El rate limiting reduce los intentos de autenticación en línea, pero no protege frente al análisis fuera de línea de un JWT capturado. Usa secretos de alta entropía para HS256, limita la vigencia de los tokens y evita exponerlos.

> [!TIP]
> 🎫 ¿Cuál es la diferencia principal entre JWT con HS256 y RS256?
> - 🔵 1. HS256 es más rápido que RS256
> - 🔴 2. HS256 usa firma simétrica, RS256 usa firma asimétrica
> - 🟢 3. RS256 es más fácil de implementar
> - 🟡 4. HS256 es más seguro para entornos distribuidos

<br>
<br>
<br>
<br>

## 3. Reto Práctico

Consulta el [reto práctico de cifrado con GPG](cifrarmensaje/README.md).

## 4. Información Adicional

### 🔄 Diferencias entre GPG y OpenSSL

**GPG (GNU Privacy Guard):**
- Usa formato PGP (Pretty Good Privacy) basado en OpenPGP
- Principalmente para cifrar archivos y correos electrónicos
- Herramienta de usuario a usuario

**OpenSSL:**
- Usa claves en formato PEM basadas en estándares PKCS#1, PKCS#8, o X.509
- Principalmente para SSL/TLS, certificados digitales y firmas criptográficas
- Más estándar para certificados y comunicación SSL/TLS

### 🔧 Generar claves PEM con OpenSSL

Las claves OpenPGP de GPG no se convierten a PEM con `gpg --dearmor`: ese comando solo convierte una clave ASCII-armored a formato binario OpenPGP. Si necesitas claves PEM para OpenSSL, genera un par independiente:

```bash
# Generar una clave privada RSA protegida con contraseña
openssl genpkey -algorithm RSA -out clave_privada.pem -aes-256-cbc

# Obtener la clave pública correspondiente
openssl pkey -in clave_privada.pem -pubout -out clave_publica.pem
```

### 📚 Recursos Adicionales

*   **Certificados digitales:** [FNMT](https://www.fnmt.es/)
*   **GnuPG:** [gnupg.org](https://gnupg.org/)
*   **OpenSSL:** [openssl.org](https://www.openssl.org/)
*   **Historia de Enigma:** [Wikipedia](https://es.wikipedia.org/wiki/Enigma_(máquina))
*   **JWT Debugger:** [jwt.io](https://www.jwt.io/)

## Conclusión

El uso de criptografía con claves pública y privada, junto con certificados digitales y funciones hash, es fundamental para la seguridad digital moderna. Comprender estos conceptos y saber utilizar herramientas como GPG, SSH y HTTPS nos permite proteger nuestra información y garantizar su autenticidad en un mundo cada vez más conectado.

La seguridad no es un producto, sino un proceso continuo que requiere comprensión de los fundamentos y práctica constante con las herramientas disponibles.
