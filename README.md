# NATIVO
Aplicación Web para el Catálogo y Gestión de Pedidos de Correas de Reloj

Este es el repositorio del frontend de la aplicación dedicada a la venta y gestión de pedidos de correas de reloj de cuero personalizadas. Desarrollado en Angular, permite a los clientes visualizar el catálogo de productos y solicitar pedidos personalizados, que se procesan en el backend (Spring Boot).

## 🌟 Características Principales

Catálogo de Productos: Vista interactiva y filtrable de todas las correas de cuero disponibles, con detalles, tipos de piel y opciones de color.

Formulario de Pedido Personalizado: Interfaz intuitiva para que el cliente especifique el modelo, medidas, tipo de costura y acabados deseados.

Gestión de Pedidos: Envío de la solicitud de pedido a la API de Spring Boot.

Generación y Envío de PDF (Backend): Una vez el pedido es aceptado por la API, el backend se encarga de generar un PDF con el resumen del pedido y enviarlo por WhatsApp al cliente (la funcionalidad de la UI es enviar el objeto de pedido a la API).

🛠️ Stack Tecnológico (Frontend)

| Tecnología | Version      | Descripción                                     |
|:-----------|:------------:|:------------------------------------------------|
| `Framework`  | Angular 14    |Base para el desarrollo de la interfaz de usuario.|
| `Lenguaje`    | Typescript    | Lenguaje tipado para una mayor robustez del código. |
| `Estilos`   | CSS / Sass   | Para un diseño adaptable (responsive) y limpio. |
| `Librerías UI`   | (A definir)   | Se recomienda Tailwind CSS o Angular Material. |

⚙️ Requisitos Previos

Antes de empezar, asegúrate de tener instalado:

- Node.js (versión recomendada por Angular 14).

- npm (Node Package Manager).

- Angular CLI (instálalo globalmente con npm install -g @angular/cli).

🚀 Configuración e Instalación

Sigue estos pasos para poner en marcha el proyecto localmente.

1. Clonar el Repositorio

git clone [https://www.youtube.com/watch?v=W3ARA19UB4w](https://www.youtube.com/watch?v=W3ARA19UB4w)
cd artesano-cuero-ui


2. Instalar Dependencias

Desde el directorio raíz del proyecto:

npm install


3. Configurar la Conexión a la API (Spring Boot)

Debes asegurarte de que la URL base de tu backend (Spring Boot) esté configurada correctamente en el archivo de entorno.

Modifica el archivo src/environments/environment.ts o src/environments/environment.prod.ts (para producción):

export const environment = {
  production: false,
  // Asegúrate de que esta URL coincida con la dirección donde corre tu API de Spring Boot
  apiUrl: 'http://localhost:8080/api/pedidos' 
};


4. Ejecutar el Servidor de Desarrollo

Ejecuta el comando para levantar la aplicación en modo de desarrollo:

ng serve


Navega a http://localhost:4200/. La aplicación se recargará automáticamente si cambias alguno de los archivos fuente.

📦 Estructura del Proyecto

Esta es una vista general de la estructura principal de la aplicación Angular:
<pre>
src/
├── app/
│   ├── components/       # Componentes reutilizables (Botones, Tarjetas)
│   ├── core/             # Servicios de autenticación, interceptores, etc.
│   ├── features/
│   │   ├── catalog/      # Módulo para el catálogo de correas
│   │   └── orders/       # Módulo para el formulario y seguimiento de pedidos
│   ├── models/           # Interfaces y tipos de datos (Correa, Pedido)
│   └── shared/           # Módulos y pipes compartidos
├── assets/               # Imágenes, íconos y otros recursos
├── environments/         # Configuración del entorno (API URLs)
└── styles.scss           # Estilos globales de la aplicación
</pre>

📝 Scripts de Utilidad

Comando

Descripción

ng serve

Inicia el servidor de desarrollo local en http://localhost:4200/.

ng build

Compila el proyecto. Los archivos de salida se guardan en el directorio dist/.

ng test

Ejecuta las pruebas unitarias a través de Karma.

ng lint

Analiza el código para encontrar errores y problemas de estilo.

🤝 Contribución

¡Todas las contribuciones son bienvenidas! Si deseas mejorar el código o reportar un error, por favor abre un issue o envía un pull request.

📄 Licencia

Este proyecto está bajo la licencia [Especificar Licencia, e.g., MIT].
