# Reto Práctico

### 🎯 Objetivo
Enviar un archivo cifrado donde escribas "qué te llevas" de esta sesión con la clave pública de Jorge Benítez para que solo él pueda descifrarlo. También puedes hacer lo mismo con un compi.

### 🛠️ Instalación de GPG

**Paso 1: Instalar GPG en tu sistema**
```bash
# Linux
sudo apt install gnupg

# macOS
brew install gnupg

# Windows
# Descargar desde: https://www.gpg4win.org/get-gpg4win.html
```

### 🔑 Configuración Inicial

**Paso 2: Generar tu par de claves**
```bash
gpg --gen-key
# Te pedirá: nombre, apellido, correo electrónico y contraseña
```

**Paso 3: Verificar que las claves se crearon**
```bash
gpg --list-keys
```

### 📝 Pasos del Reto

**Paso 4: Importar la clave pública de Jorge directamente**
```bash
# Crear un archivo con la clave pública
cat > jorge_clave_publica.asc << 'EOF'
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: GPGTools - https://gpgtools.org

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
=hMXW
-----END PGP PUBLIC KEY BLOCK-----
EOF

# Importar la clave desde el archivo
gpg --import jorge_clave_publica.asc
```

**Paso 5: Crear tu archivo de reflexión**
```bash
echo "Lo que me llevo de esta sesión..." > reto-minombre.txt
```

**Paso 6: Cifrar el archivo**
```bash
gpg --output reto-minombre.gpg --encrypt --recipient jorgebenitezlopez@gmail.com reto-minombre.txt
```

### 🔧 Comandos Adicionales Útiles

**Exportar tu clave pública para compartirla:**
```bash
gpg --export -a "TuNombre" > clave_publica.asc
```

**Cifrar archivo para ti mismo:**
```bash
gpg --output archivo_cifrado.gpg --encrypt --recipient TuCorreo archivo.txt
```

**Descifrar archivo:**
```bash
gpg -d archivo_cifrado.gpg
```

> [!TIP]
> 🎯 ¿Por qué es importante usar la clave pública correcta del destinatario al cifrar un archivo?
> - 🔵 1. Para que el archivo se cifre más rápido
> - 🔴 2. Para que solo el destinatario correcto pueda descifrarlo
> - 🟢 3. Para que el archivo sea más pequeño
> - 🟡 4. Para que el archivo se pueda abrir en cualquier sistema
<br>
<br>
<br>
<br>
