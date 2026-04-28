# 🚗📡 Sistema de Rastreo en Tiempo Real | Laravel

Plataforma web desarrollada con **Laravel (PHP)** para el monitoreo y gestión de ubicaciones en tiempo real, permitiendo rastrear vehículos, personas u objetos mediante geolocalización.

---

## 📌 Descripción

El **Sistema de Rastreo en Laravel** es una solución diseñada para visualizar y gestionar información de ubicación en tiempo real.  

Permite recibir coordenadas desde dispositivos GPS o aplicaciones móviles, almacenarlas y representarlas en un mapa interactivo para facilitar el seguimiento y control.

---

## 🚀 Características

- 📍 Rastreo en tiempo real  
- 🗺️ Visualización en mapa interactivo  
- 📊 Historial de ubicaciones  
- 🚨 Alertas configurables  
- 🔐 Sistema de autenticación  
- 🧾 Registro de eventos  
- ⚡ Panel administrativo  

---

## 🛠️ Tecnologías utilizadas

- **Laravel** → Framework backend  
- **PHP** → Lógica del servidor  
- **MySQL / PostgreSQL** → Base de datos  
- **Blade** → Motor de plantillas  
- **JavaScript** → Interactividad  
- **Leaflet / Google Maps API** → Mapas  

---

## 📂 Estructura del proyecto

```
rastreo-laravel/
│
├── 📁 app/
│ ├── Models/
│ ├── Http/Controllers/
│
├── 📁 resources/
│ ├── views/
│ ├── js/
│ ├── css/
│
├── 📁 routes/
│ └── web.php
│
├── 📁 database/
│ ├── migrations/
│
├── 📁 public/
├── .env
└── README.md
```

---

## ⚙️ Requisitos

- PHP 8.0 o superior  
- Composer  
- MySQL o PostgreSQL  
- Servidor local (XAMPP, Laragon, etc.)  

---

## 🔧 Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/tuusuario/rastreo-laravel.git
```
Acceder al proyecto:
```
cd rastreo-laravel
```
Instalar dependencias:
```
composer install
```
Configurar entorno:
```
cp .env.example .env
```
Generar clave:
```
php artisan key:generate
Configurar base de datos en .env
```
Ejecutar migraciones:
```
php artisan migrate
```
---

## ▶️ Ejecución
```
php artisan serve
```
Abrir en navegador:
```
http://127.0.0.1:8000
```
---

## 💡 Funcionamiento

El sistema permite:

- 📡 Recibir coordenadas GPS
- 💾 Almacenar ubicaciones en la base de datos
- 🗺️ Mostrar posiciones en un mapa interactivo
- 📊 Consultar historial de movimientos

---

## 🎨 Interfaz

- Panel de control moderno
- Mapa interactivo en tiempo real
- Diseño responsivo

---

## 📈 Mejoras futuras

- 📱 Aplicación móvil
- 🔔 Notificaciones en tiempo real
- 📊 Dashboard analítico
- ☁️ Despliegue en la nube
- 🤖 Predicción de rutas

---

## ⚠️ Nota

Este sistema puede integrarse con dispositivos GPS reales o utilizar datos simulados para pruebas.

---

## 👨‍💻 Autor

Desarrollado por **Isai Reyes Peña**
