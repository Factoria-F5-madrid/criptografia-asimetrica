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
---

<!-- _class: lead -->

# 🎫 Reto: secreto débil en un JWT

## Actividad educativa con un token de ejemplo

---

## 📋 Contenido

1. 🎯 Objetivo del reto
2. 🔍 Qué muestra el ejemplo
3. ▶️ Preparación y ejecución
4. ⚠️ Límites y uso responsable
5. 🛡️ Idea clave

---

## 🎯 Objetivo

Comprobar si el secreto de un JWT de ejemplo firmado con un algoritmo simétrico débil aparece en un diccionario.

El programa usa `jsonwebtoken.verify` con cada línea de `rockyou.txt` como posible secreto.

---

## 🔍 Qué muestra el ejemplo

- El token de ejemplo está definido en `bruteForceJWT.js`.
- El programa informa si encuentra una coincidencia en el diccionario.
- También muestra el header y el payload, que pueden leerse sin conocer el secreto.
- Leer el contenido **no** verifica la firma.

> La prueba depende del contenido del diccionario y puede tardar.

---

## ▶️ Preparación

Desde este directorio, instala las dependencias:

```bash
npm install
```

Comprueba que `rockyou.txt` está en este mismo directorio.

---

## ▶️ Ejecución

```bash
node bruteForceJWT.js
```

Si el secreto está en el diccionario, el programa informará de la coincidencia.

---

## ⚠️ Límites y uso responsable

- Úsalo solo con tokens propios o para los que tengas autorización.
- El resultado depende del diccionario: no encontrar una coincidencia no demuestra que la clave sea segura.
- No recupera claves privadas de tokens firmados con algoritmos asimétricos.
- Un JWT firmado con HS256 no cifra el header ni el payload.

---

<!-- _class: lead -->

## 🛡️ Idea clave

Usa secretos de alta entropía, limita la vigencia de los tokens y evita exponerlos.
