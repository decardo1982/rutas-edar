# 🚛 Rutas Establecidas - Transporte EDAR S.A.

Aplicación web estática diseñada para consultar y abrir de forma rápida los **corredores autorizados para tránsito pesado** directamente en Google Maps desde dispositivos móviles.

🌐 **Sitio en producción:** https://rutas-edar.netlify.app

---

## 📋 Características principales

* **Diseño Mobile-First (APB):** Interfaz limpia, adaptable a pantallas de celulares y con botones amplios para uso operativo en cabina.
* **Buscador en tiempo real:** Permite filtrar instantáneamente por número de sucursal, localidad, corredor o nombre del cliente.
* **Filtros por categoría:**
  * `TODAS`: Muestra la totalidad de los corredores cargados.
  * `SALIDAS CD`: Recorridos desde Centro de Distribución hacia sucursales del interior (Costa, Rosario, Litoral, Mendoza, Neuquén).
  * `CLIENTES / CARGA`: Rutas de acceso a plantas de carga y retornos a Buenos Aires (Ilolay, McCain, Famaba).
* **Alertas operativas:** Destaca restricciones de circulación, portones de ingreso específicos, paradas autorizadas y controles bromatológicos.
* **Integración con Google Maps:** Cada tarjeta enlaza directamente a una traza personalizada en Google My Maps con el recorrido forzado para vehículos pesados.

---

## 📂 Estructura del repositorio

* `index.html`: Estructura principal, estilos CSS y lógica de filtrado en JS.
* `logo-edar.png`: Logotipo completo utilizado en el encabezado de la web.
* `logo-planeta.jpg`: Imagen optimizada para vista previa al compartir en WhatsApp (Open Graph).
* `logo.png`: Favicon e ícono de acceso directo para pantalla de inicio móvil.
* `README.md`: Documentación del proyecto.

---

## 🛠️ Cómo agregar o modificar una ruta

El proyecto no requiere compilación ni dependencias externas. Para sumar un nuevo corredor:

1. Crear el mapa en **Google My Maps**, trazar la ruta forzada para tránsito pesado y habilitar el enlace compartido en modo *Lector*.
2. Editar el archivo `index.html` y duplicar uno de los bloques de tarjeta (`tarjeta-ruta`) dentro de `lista-rutas`:
   * Usar la clase `cd` para **Salidas desde CD** (borde y botón azul).
   * Usar la clase `cliente` para **Cargas de Clientes / Regresos** (borde y botón verde).
3. Actualizar el texto de la etiqueta, título, detalle de rutas, alerta amarilla y pegar el enlace de Google My Maps en el atributo `href` del botón.
4. Guardar los cambios con **Commit changes** en la rama `main`. **Netlify** detectará la actualización y desplegará la nueva versión automáticamente en segundos.

---

## 📱 Instalación como acceso directo en celulares

Para que los choferes lo utilicen como una aplicación nativa:

1. Abrir `https://rutas-edar.netlify.app` desde el navegador del teléfono.
2. Tocar el menú del navegador (**⋮** en Chrome / **Compartir** en Safari).
3. Seleccionar **"Añadir a pantalla de inicio"**.
