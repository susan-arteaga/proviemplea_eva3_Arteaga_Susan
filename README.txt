# ProviEmplea API - Sistema de Documentación OpenAPI / Swagger

Este proyecto contiene el desarrollo preliminar del Backend para la plataforma digital **ProviEmplea**, una vitrina online diseñada para vincular a vecinas y vecinos de Providencia con futuras empresas empleadoras mediante un modelo de **búsqueda inversa de empleo**. 

Para garantizar un proceso de selección justo, transparente y libre de sesgos inconscientes, la plataforma implementa de forma estricta la arquitectura de **CV Ciego**, omitiendo datos sociodemográficos identificables en sus fases iniciales de reclutamiento.

---

## :rocket: Requisitos y Arquitectura del Entorno

* **Framework:** Laravel 11.x (PHP 8.2+)
* **Contenedores:** Docker + Docker Compose (Servicio de aplicación `app`)
* **Paquete de OpenAPI:** L5-Swagger v6.x (Basado en `swagger-php` v4.8)
* **Compatibilidad de Lectura:** Configuración Dual-Core activa (Procesa tanto Atributos nativos de PHP como bloques de comentarios DocBlocks tradicionales).

---

## :tools: Instrucciones de Despliegue y Generación

Para levantar el entorno virtualizado y compilar el contrato de la API, ejecute los siguientes comandos en su terminal:

1. **Levantar los contenedores de Docker:**
   ```bash
   docker compose up -d

2. **Limpiar la cache profunda de la aplicación y optimizar el mapa de clases:**

docker compose exec -u root app php artisan optimize:clear
docker compose exec -u root app composer dump-autoload -o

3. **Compilar el Contrato de Swagger (Generación limpia de especificación):**

docker compose exec -u root app php artisan l5-swagger:generate