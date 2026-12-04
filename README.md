# API de Facturación Electrónica – Greenter

API REST desarrollada con **Laravel 12** y **Greenter** para integrar procesos de facturación electrónica en Perú con los sistemas que necesiten emitir comprobantes electrónicos y comunicarse con SUNAT.

El objetivo del proyecto es ofrecer una capa de integración que permita a otros sistemas —por ejemplo, aplicaciones web, sistemas de ventas, ERP o puntos de venta— consumir los servicios de facturación mediante solicitudes HTTP.

## Características

- API REST construida con Laravel 12.
- Integración con la librería [Greenter](https://greenter.dev/) para los procesos de facturación electrónica.
- Comunicación con los servicios de SUNAT, según la configuración del entorno.
- Uso de respuestas HTTP y datos JSON para la integración con aplicaciones externas.
- Arquitectura preparada para separar la lógica de la API de los sistemas clientes.

> **Importante:** consulta las rutas definidas en `routes/api.php` y la implementación actual del proyecto para conocer los endpoints, comprobantes y operaciones que se encuentran habilitados. No se deben asumir rutas o funcionalidades que no estén implementadas.

## Tecnologías

- PHP 8.2 o superior.
- Laravel 12.
- Composer.
- MySQL.
- Greenter.
- Laravel Sanctum y/o JWT Auth, según el mecanismo de autenticación configurado en el proyecto.
- Node.js y npm, si necesitas compilar los recursos frontend incluidos.

## Requisitos

- PHP 8.2 o superior.
- Composer.
- MySQL.
- Extensiones PHP requeridas por Laravel y Greenter, como `soap`, `curl`, `openssl` y `zlib`.
- Certificado digital válido para el emisor, cuando corresponda.
- Credenciales SOL y configuración del ambiente SUNAT (Beta o Producción), según el uso previsto.

Verifica que las extensiones estén habilitadas en el `php.ini` utilizado por tu instalación de PHP.

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/jave1992/facturacion-greenter.git
cd facturacion-greenter
```

### 2. Instalar dependencias

```bash
composer install
```

### 3. Configurar el entorno

Copia el archivo de ejemplo:

```bash
cp .env.example .env
```

En Windows puedes copiar manualmente `.env.example` y renombrar la copia como `.env`.

Genera la clave de Laravel:

```bash
php artisan key:generate
```

### 4. Configurar la base de datos

Crea una base de datos MySQL y configura las credenciales en `.env`:

```env
APP_NAME="API Facturacion Greenter"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=facturacion_greenter
DB_USERNAME=root
DB_PASSWORD=
```

Adapta estos valores a tu entorno local o servidor.

### 5. Ejecutar migraciones

```bash
php artisan migrate
```

Si el proyecto incluye seeders y necesitas cargar datos iniciales:

```bash
php artisan db:seed
```

### 6. Iniciar la API

```bash
php artisan serve
```

Por defecto, la aplicación estará disponible en:

```text
http://127.0.0.1:8000
```

Las rutas de la API deben consultarse en `routes/api.php` y probarse usando la URL base anterior junto con el prefijo definido por Laravel.

## Configuración de Greenter y SUNAT

Para emitir comprobantes electrónicos se deben configurar los datos y credenciales del emisor de acuerdo con la implementación del proyecto.

Entre los elementos que normalmente intervienen se encuentran:

- Datos del emisor: RUC, razón social y domicilio fiscal.
- Usuario y contraseña SOL.
- Certificado digital y contraseña correspondiente.
- Ambiente de envío: Beta o Producción.
- Parámetros y servicios SUNAT aplicables al tipo de comprobante.

Revisa los archivos de configuración y servicios del proyecto para identificar los nombres exactos de las variables requeridas. No agregues credenciales reales directamente al código fuente.

Documentación oficial:

- [Greenter – Documentación](https://greenter.dev/)
- [Greenter – Repositorio](https://github.com/thegreenter/greenter)
- [SUNAT – Comprobantes de Pago](https://www.sunat.gob.pe/)

## Consumo de la API

La API se consume mediante peticiones HTTP. Utiliza el método, endpoint, parámetros y estructura JSON definidos por las rutas y validaciones implementadas en el proyecto.

Ejemplo genérico de una solicitud JSON:

```http
POST /api/endpoint
Accept: application/json
Content-Type: application/json
Authorization: Bearer TU_TOKEN
```

```json
{
  "campo": "valor"
}
```

El endpoint, los campos del cuerpo y el mecanismo de autenticación del ejemplo son ilustrativos. Sustitúyelos por los valores reales definidos en esta API.

Para identificar las rutas disponibles, ejecuta:

```bash
php artisan route:list --path=api
```

Para filtrar rutas relacionadas con facturación:

```bash
php artisan route:list
```

## Autenticación

Si la API tiene autenticación habilitada, primero debes obtener un token mediante el endpoint de autenticación implementado y enviarlo en las solicitudes protegidas:

```http
Authorization: Bearer TU_TOKEN
```

El mecanismo exacto (Sanctum, JWT u otro), la ruta para obtener el token y su vigencia dependen de la configuración actual del proyecto.

## Comandos útiles

| Comando | Descripción |
|---|---|
| `php artisan serve` | Inicia el servidor local. |
| `php artisan route:list --path=api` | Muestra las rutas de la API. |
| `php artisan migrate` | Ejecuta las migraciones. |
| `php artisan db:seed` | Ejecuta los seeders. |
| `php artisan optimize:clear` | Limpia las cachés de Laravel. |
| `php artisan test` | Ejecuta las pruebas automatizadas. |

## Seguridad

- No subas el archivo `.env` al repositorio.
- No publiques tokens, credenciales SOL ni contraseñas.
- Protege los certificados digitales y sus claves privadas.
- Usa HTTPS en los ambientes desplegados.
- Mantén `APP_DEBUG=false` en producción.
- Restringe el acceso a los endpoints que requieran autenticación.
- No expongas información sensible en las respuestas ni en los registros.

## Desarrollo

Desarrollado con Laravel 12 y Greenter para facilitar la integración de sistemas con la facturación electrónica en Perú.