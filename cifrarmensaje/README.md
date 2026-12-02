---
marp: true
theme: default
paginate: true
style: |
  section {
    background: rgb(58, 58, 58);
    color: white;
  }
  h1, .lead {
    color: white;
  }
  a {
    color: #8fd3ff;
  }
  blockquote {
    color: white;
    border-left: 5px solid white;
  }
  section.question {
    background: rgb(26, 42, 58);
  }
  section.question h2 {
    display: inline-block;
    color: #0b2239;
    background: #8fd3ff;
    padding: 0.2em 0.7em;
    border-radius: 6px;
  }
  section.question ul {
    border-left: 5px solid #8fd3ff;
    padding-left: 1em;
  }
---

<!-- _class: lead -->

# 🔐 Reto práctico: cifrar un mensaje con GPG

## Comparte lo que te llevas de la sesión

---

## 📋 Contenido

1. 🎯 Objetivo del reto
2. 🔄 GPG y OpenSSL
3. 🔧 Generar claves PEM
4. 🛠️ Preparar GPG y las claves
5. 🔒 Cifrar el mensaje
6. 🧰 Otros comandos y pregunta de repaso

---

## 🎯 Objetivo

Envía un archivo cifrado con la clave pública de Jorge Benítez para que solo él pueda descifrarlo.

También puedes repetir el ejercicio con un compañero usando su clave pública.

---

## 🔄 GPG y OpenSSL

**GPG**

- Trabaja con el formato OpenPGP.
- Se utiliza para cifrar archivos y correos.
- Está orientado al intercambio entre usuarios.

**OpenSSL**

- Trabaja con formatos como PEM y estándares como PKCS#8 y X.509.
- Se usa para TLS, certificados y operaciones criptográficas.

---

## 🔧 Generar claves PEM con OpenSSL

Las claves OpenPGP no se convierten a PEM con `gpg --dearmor`: ese comando solo pasa de ASCII-armored a binario OpenPGP.

Para generar un par independiente:

```bash
# Clave privada RSA protegida con contraseña
openssl genpkey -algorithm RSA -out clave_privada.pem -aes-256-cbc

# Clave pública correspondiente
openssl pkey -in clave_privada.pem -pubout -out clave_publica.pem
```

---

## 🛠️ Instalar GPG

```bash
# Linux
sudo apt install gnupg

# macOS
brew install gnupg
```

En Windows, descarga Gpg4win desde [gpg4win.org](https://www.gpg4win.org/get-gpg4win.html).

---

## 🔑 Crear tu par de claves

```bash
gpg --gen-key
```

Sigue las indicaciones para introducir tu nombre, correo electrónico y una contraseña.

Comprueba que se han creado las claves:

```bash
gpg --list-keys
```

---

## 📥 Importar la clave pública de Jorge

La clave pública está en [`jorge_clave_publica.asc`](jorge_clave_publica.asc). Descárgala o sitúate en el directorio del reto y ejecuta:

```bash
gpg --import jorge_clave_publica.asc
```

Antes de cifrar información sensible, verifica la identidad y huella de la clave del destinatario por un canal confiable.

---

## 📝 Crear el mensaje

Escribe una reflexión breve sobre lo que te llevas de la sesión:

```bash
echo "Lo que me llevo de esta sesión..." > reto-minombre.txt
```

---

## 🔒 Cifrar el archivo

```bash
gpg --output reto-minombre.gpg \
  --encrypt \
  --recipient jorgebenitezlopez@gmail.com \
  reto-minombre.txt
```

El destinatario necesita conservar su clave privada para descifrarlo.

---

## 🧰 Otros comandos útiles

```bash
# Exportar tu clave pública
gpg --export -a "TuNombre" > clave_publica.asc

# Cifrar un archivo para ti
gpg --output archivo_cifrado.gpg \
  --encrypt --recipient TuCorreo archivo.txt

# Descifrar un archivo recibido
gpg -d archivo_cifrado.gpg
```

---

<!-- _class: lead -->

## ✅ Para recordar

Usa la **clave pública correcta** del destinatario y verifica su huella.

Así, solo quien posee la clave privada correspondiente podrá descifrar el archivo.

---

<!-- _class: question -->

## 🤔 Pregunta de repaso · Cifrado con GPG

¿Por qué es importante usar la clave pública correcta del destinatario?

- A. Para que el archivo se cifre más rápido
- B. Para que solo el destinatario correcto pueda descifrarlo
- C. Para que el archivo sea más pequeño
- D. Para que el archivo se pueda abrir en cualquier sistema
