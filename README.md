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
```
---

## 👥 Autores

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/NereaV04">
        <img src="https://github.com/NereaV04.png" width="100px;" style="border-radius: 50%" alt="Avatar Nerea"/><br />
        <sub><b>Nerea</b></sub>
      </a><br />
    </td>
    <td align="center">
      <a href="https://github.com/LauraLG2000">
        <img src="https://github.com/LauraLG2000.png" width="100px;" style="border-radius: 50%" alt="Avatar Laura"/><br />
        <sub><b>Laura</b></sub>
      </a><br />
    </td>
  </tr>
</table>

🏆 **Créditos**

Este proyecto fue ideado y desarrollado como parte de la entrega para el Proyecto Final de Grado de **2º DAW**
