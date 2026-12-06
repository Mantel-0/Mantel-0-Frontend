# Mantel 0 — Frontend (Aplicación Web SPA)

Interfaz web de **Mantel 0**, aplicación de página única (SPA) diseñada con enfoque *mobile first* para que establecimientos de hostelería publiquen excedentes diarios y organizaciones sociales soliciten y gestionen su recogida en tiempo real.

Proyecto Intermodular de 2º DAM/DAW (Curso 2026–2027) — Fundación San Valero / SEAS.

---

## Stack tecnológico

* **Framework:** Vue.js (HTML5, CSS3, JavaScript)
* **Maquetación y estilos:** Bootstrap (*responsive* / *mobile first*)
* **Comunicación con Backend:** Peticiones HTTPS/JSON autenticadas mediante cabecera JWT (`Authorization: Bearer <token>`)
* **Diseño UI/UX:** Figma (guía de estilo y prototipo navegable) y Adobe Photoshop (logotipo y recursos gráficos)
* **Despliegue previsto:** Amazon EC2

---

## Funcionalidades por rol

* **Acceso común:** Registro con selección de rol, inicio de sesión con almacenamiento del token JWT, y reporte/consulta de incidencias (técnicas de la app o asociadas a un pedido).
* **Rol Hostelería:**
  * Alta y consulta de ingredientes y alérgenos.
  * Publicación y edición de platos elaborados y lotes de despensa con control de cantidad inicial, stock y hora límite de recogida.
  * Panel de pedidos recibidos con actualización de estado (*en curso*, *preparado*, *listo para recoger*, *recogido*).
* **Rol Organización:**
  * Consulta del catálogo de ofertas activas con filtros, alérgenos y stock disponible en tiempo real.
  * Carrito de solicitud y confirmación de pedidos por establecimiento.

---

## Estructura prevista del repositorio

```text
mantel0-frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── views/
│   ├── router/
│   └── services/
├── .gitignore
└── README.md