# Prueba de fuerza bruta de un JWT

Este ejemplo educativo comprueba si el secreto de un JWT firmado con un algoritmo simétrico débil aparece en un diccionario. El programa lee `rockyou.txt`, prueba cada línea como posible secreto con `jsonwebtoken.verify` e informa si encuentra una coincidencia. También muestra la cabecera y el contenido del token, que pueden leerse sin conocer el secreto; eso no verifica su firma.

El token de ejemplo está definido en `bruteForceJWT.js`. Para probarlo:

1. Instala las dependencias:

   ```bash
   npm install
   ```

2. Coloca el archivo `rockyou.txt` en este directorio.
3. Ejecuta el programa:

   ```bash
   node bruteForceJWT.js
   ```

Úsalo solo con tokens propios o para los que tengas autorización. La prueba depende del diccionario y puede tardar; no recupera claves privadas de tokens firmados con algoritmos asimétricos.
