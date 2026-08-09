# 🐕 AndesK9

**AndesK9** es una plataforma web para la gestión y comercialización de servicios de entrenamiento canino a domicilio. El sistema permite a los clientes consultar servicios, registrarse, iniciar sesión, seleccionar una comuna y horario disponible, reservar servicios y realizar el proceso de pago.

La plataforma también incorpora un sistema de administración para gestionar usuarios, servicios, horarios, disponibilidad y otros elementos necesarios para la operación del negocio.

---

## 📌 Características principales

### 👤 Gestión de usuarios

* Registro de nuevos clientes.
* Inicio de sesión mediante correo y contraseña.
* Autenticación mediante **JWT**.
* Control de acceso según rol.
* Gestión de usuarios.
* Roles diferenciados:

  * Administrador
  * Entrenador
  * Cliente
  * Invitado

### 📅 Sistema de reservas

Los clientes pueden seleccionar:

1. Día de atención.
2. Comuna.
3. Horario disponible.
4. Dirección donde se realizará el servicio.
5. Servicio de entrenamiento.

El sistema registra la reserva asociándola al usuario, servicio, dirección, fecha, hora, precio, estado y duración del servicio.

La disponibilidad de horarios se obtiene desde la base de datos y se estructura dinámicamente para facilitar su selección desde el frontend.

### 🐶 Gestión de servicios

El sistema permite administrar los servicios ofrecidos por AndesK9, incluyendo información como:

* Nombre del servicio.
* Descripción.
* Precio.
* Duración.
* Imágenes.
* Disponibilidad.

Los administradores pueden realizar operaciones CRUD sobre los servicios.

### 💳 Sistema de pagos

AndesK9 incorpora integración con **Webpay** para gestionar el proceso de pago de los servicios.

El flujo contempla:

```text
Cliente
   │
   ▼
Selecciona servicio
   │
   ▼
Selecciona fecha y horario
   │
   ▼
Confirma reserva
   │
   ▼
Backend
   │
   ▼
Generación de transacción
   │
   ▼
Webpay
   │
   ▼
Confirmación de pago
   │
   ▼
Actualización de reserva
```

La integración permite conectar el frontend, backend y plataforma de pagos para completar el proceso de compra.

### 🎟️ Sistema de cupones

El proyecto contempla gestión de cupones y descuentos asociados a los servicios, permitiendo aplicar promociones durante el proceso de compra.

### 📰 Contenido y comunicación

La plataforma también contempla funcionalidades orientadas a la comunicación con los clientes:

* Noticias.
* Consejos relacionados con el cuidado y entrenamiento canino.
* Formularios de contacto.
* Feedback de clientes.
* Enlaces a redes sociales.

---

# 🏗️ Arquitectura

AndesK9 utiliza una arquitectura **Full Stack**, separando el frontend de la API backend.

```text
┌─────────────────────────────┐
│          Cliente            │
│       Navegador Web         │
└──────────────┬──────────────┘
               │
               │ HTTP / REST API
               ▼
┌─────────────────────────────┐
│       Frontend React        │
│                             │
│ - Componentes               │
│ - Formularios               │
│ - Reservas                  │
│ - Autenticación             │
│ - Paneles                   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Node.js + Express      │
│                             │
│ - API REST                  │
│ - Autenticación             │
│ - Reservas                  │
│ - Usuarios                  │
│ - Servicios                 │
│ - Pagos                     │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│           MySQL             │
│                             │
│ - Usuarios                  │
│ - Servicios                 │
│ - Reservas                  │
│ - Horarios                  │
│ - Cupones                   │
└─────────────────────────────┘
```

---

# 🛠️ Tecnologías utilizadas

## Frontend

* **React**
* **JavaScript / ES6+**
* **Axios**
* **React Router**
* **Bootstrap**
* **Reactstrap**

## Backend

* **Node.js**
* **Express.js**
* **JavaScript**
* **JWT**
* **Bcrypt**
* **Multer**
* APIs REST

## Base de datos

* **MySQL**
* SQL
* Relaciones entre usuarios, servicios, reservas y horarios.

## Integraciones

* **Webpay**
* Google Maps API
* Redes sociales

## Infraestructura

* **Google Cloud**
* Linux Server
* Git / GitHub

---

# 🔐 Autenticación

La autenticación utiliza **JSON Web Tokens (JWT)**.

El flujo básico es:

```text
Login
  │
  ▼
Validación de credenciales
  │
  ▼
Comparación de contraseña
  │
  ▼
Generación JWT
  │
  ▼
Frontend almacena sesión
  │
  ▼
Acceso según rol
```

Las contraseñas son procesadas mediante **bcrypt**, evitando almacenar las contraseñas directamente en texto plano.

---

# 📂 Estructura del proyecto

Una estructura general del proyecto es:

```text
andes-k9/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── context/
│       ├── services/
│       └── App.js
│
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── uploads/
│
├── database/
│   └── *.sql
│
├── package.json
└── README.md
```

> La estructura exacta puede variar dependiendo de la versión del proyecto.

---

# 🗄️ Modelo de datos

Entre las entidades principales utilizadas por el sistema se encuentran:

```text
USUARIO
   │
   ├───────────────┐
   │               │
   ▼               ▼
RESERVA         ROL
   │
   │
   ▼
SERVICIO
   │
   ▼
HORARIO
```

Una reserva contiene información como:

* `id_appoin`
* `id_user`
* `service_id`
* `address_appoin`
* `full_address`
* `date_appoin`
* `service_price`
* `status`
* `duration_weeks`

Ejemplo:

```text
id_appoin:       3
id_user:         1
service_id:      2
address_appoin:  Comuna Ejemplo
full_address:    Calle Ejemplo 123
date_appoin:     2024-11-21 00:00:00
service_price:   50000.00
status:          En proceso
duration_weeks:  4
```

---

# 🚀 Instalación

## 1. Clonar el repositorio

```bash
git clone https://github.com/GiovanniPineapple/2024_2_MA_CAPSTONE_001D_GRUPO_11.git
```

```bash
cd 2024_2_MA_CAPSTONE_001D_GRUPO_11
```

## 2. Instalar dependencias

En el backend:

```bash
npm install
```

En el frontend:

```bash
npm install
```

---

# ⚙️ Configuración

Es necesario configurar las variables de entorno utilizadas por el backend.

Ejemplo:

```env
PORT=5000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_password
DB_NAME=andes_k9

JWT_SECRET=tu_secret

WEBPAY_COMMERCE_CODE=tu_commerce_code
WEBPAY_API_KEY=tu_api_key
```

> No se deben subir archivos `.env` con credenciales reales al repositorio.

---

# ▶️ Ejecución

## Backend

```bash
npm start
```

El servidor estará disponible normalmente en:

```text
http://localhost:5000
```

## Frontend

```bash
npm start
```

El frontend estará disponible normalmente en:

```text
http://localhost:3000
```

---

# 🔌 Principales endpoints

### Autenticación

```http
POST /login
```

Inicio de sesión.

### Reservas

```http
POST /appointments/confirmappointment
```

Crea una nueva reserva.

```http
GET /appointments/select-appointment
```

Obtiene los horarios disponibles organizados por día, comuna y horario.

### Horarios

```http
GET /appointments/available-hours
```

Obtiene los horarios disponibles.

```http
DELETE /appointments/delete-available-hour/:id
```

Elimina un horario disponible.

---

# 📋 Flujo de una reserva

```text
1. Cliente inicia sesión
          ↓
2. Selecciona un servicio
          ↓
3. Selecciona día
          ↓
4. Selecciona comuna
          ↓
5. Selecciona horario
          ↓
6. Ingresa dirección
          ↓
7. Confirma reserva
          ↓
8. Se registra en MySQL
          ↓
9. Se inicia proceso de pago
          ↓
10. Webpay procesa la transacción
          ↓
11. Se confirma el pago
```

---

# 🎯 Objetivo del proyecto

El objetivo de AndesK9 es digitalizar la gestión de un servicio de entrenamiento canino a domicilio, centralizando en una sola plataforma:

* Gestión de clientes.
* Gestión de entrenadores.
* Administración de servicios.
* Gestión de horarios.
* Reservas.
* Control de disponibilidad.
* Promociones y cupones.
* Pagos electrónicos.
* Comunicación con clientes.

De esta manera, se busca reducir procesos manuales y facilitar tanto la administración del negocio como la experiencia del cliente.

---

# 👨‍💻 Proyecto académico

**AndesK9** fue desarrollado como proyecto **Capstone**, aplicando conocimientos de desarrollo de software, bases de datos, desarrollo web, APIs, autenticación, integración de servicios externos y despliegue de aplicaciones.

---

# 📌 Estado del proyecto

🚧 **En desarrollo**

El proyecto continúa incorporando mejoras y correcciones en funcionalidades relacionadas con reservas, pagos, administración y experiencia de usuario.

---

# 👤 Autor

**Giovanni Piña**

Ingeniero en Informática.

### Tecnologías principales

`React` · `Node.js` · `Express` · `MySQL` · `JavaScript` · `JWT` · `Webpay` · `Google Cloud`

---

## 📄 Licencia

Este proyecto fue desarrollado con fines académicos y de portafolio.
