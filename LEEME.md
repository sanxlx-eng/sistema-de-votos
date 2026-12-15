# Votación en vivo — cómo ponerla en internet

Los votantes solo abren un enlace o escanean el QR. No necesitan cuenta,
no instalan nada y no importa en qué equipo estén.

Tú haces el montaje una vez. Durante la reunión, el moderador abre y
cierra las encuestas desde su enlace.

---

## 1. Prepara tus preguntas (opcional, pero recomendado)

Abre `encuestas.json` con el Bloc de notas y escribe tus encuestas.
Respeta las comillas y las comas. Ejemplo de una encuesta:

```json
{
  "titulo": "Plan del trimestre",
  "abierta": false,
  "preguntas": [
    { "pregunta": "¿Que priorizamos?", "respuestas": ["Producto", "Ventas"] }
  ]
}
```

- `abierta: false` → queda oculta hasta que el moderador la abra.
- `abierta: true` → se puede votar desde el primer momento.

El moderador también puede crear encuestas desde su panel durante la
reunión, así que esto solo te ahorra tiempo.

---

## 2. Sube los archivos a GitHub (gratis, sin instalar nada)

1. Entra a **github.com** y crea una cuenta si no tienes.
2. Botón **New** → nombre: `votacion` → marca **Public** → **Create repository**.
3. En la página del repositorio, pulsa **uploading an existing file**.
4. Arrastra los tres archivos: `votacion.js`, `package.json`, `encuestas.json`.
5. Pulsa **Commit changes**.

---

## 3. Publícalo en Render (gratis, sin tarjeta)

1. Entra a **render.com** y pulsa **Get Started** → **Sign in with GitHub**.
2. **New +** → **Web Service** → elige tu repositorio `votacion`.
3. Rellena así:
   - **Language / Runtime:** Node
   - **Build Command:** déjalo vacío
   - **Start Command:** `node votacion.js`
   - **Instance Type:** **Free**
4. Abre **Advanced** → **Add Environment Variable**:
   - **Key:** `ADMIN_KEY`
   - **Value:** una clave que inventes, por ejemplo `reunion2026`
5. Pulsa **Create Web Service** y espera a que diga **Live**.

Render te da una dirección parecida a:
`https://votacion-abc1.onrender.com`

---

## 4. Los dos enlaces

- **Para los votantes** (y el del QR):
  `https://TU-DIRECCION.onrender.com`
- **Para el moderador** (resultados y control):
  `https://TU-DIRECCION.onrender.com/admin?k=reunion2026`
  (cambia `reunion2026` por la clave que pusiste)

Pásale al moderador **solo** el enlace de moderador: quien lo tenga puede
abrir, cerrar y borrar encuestas. El QR para proyectar está dentro de su
panel.

---

## 5. Lo que debe saber el moderador

- Abrir su panel **5 o 10 minutos antes**. En el plan gratis el servicio se
  duerme cuando nadie lo usa y la primera carga puede tardar hasta un
  minuto. Después va rápido.
- Dejar su pestaña abierta durante toda la reunión.
- Cada encuesta empieza oculta: pulsar **Abrir votación** cuando toque.
- Al pulsar **Cerrar y mostrar ganadores**, todos ven los resultados.
- Mientras una encuesta está abierta, los resultados solo los ve él.

## Aviso sobre los votos

En el plan gratis, si el servicio se reinicia o se duerme se pierden los
votos y los nombres de quienes entraron. Las encuestas de `encuestas.json`
vuelven solas. Mientras haya gente con la página abierta no se duerme, así
que el riesgo real es antes de empezar: que el moderador abra su panel y
confirme que las encuestas están ahí.

Si quieres que los votos nunca se pierdan, hay que pagar un plan con disco
o conectar una base de datos.

---

## Cambiar las preguntas después

Edita `encuestas.json` en GitHub (botón del lápiz) y guarda. Render vuelve
a publicar solo en un par de minutos. Ojo: las encuestas precargadas se
cargan únicamente cuando todavía no hay ninguna.

## Si prefieres probarlo en un computador

Con Node.js instalado, en la carpeta de los archivos:

```
node votacion.js
```

Te imprime el enlace del panel y el de los votantes, que funciona para
cualquiera en el mismo wifi.
