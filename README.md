# 📂 Sistema de Búsqueda y Administración de Documentos Empresariales

![Estado](https://img.shields.io/badge/Estado-Funcional-success)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.15.0-005571?logo=elasticsearch)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python)

**Universidad:** Universidad Privada Antenor Orrego (UPAO)  
**Curso:** Sistemas de Gestión de Bases de Datos (SGBD)  
**Docente:** Ing. Heber Abanto Cabrera  
**Grupo:** 01  
**Proyecto:** Trabajo Final NoSQL  
**Motor NoSQL:** Elasticsearch  
**Estado:** Implementado y validado en entorno local.

---

## 📑 Tabla de contenido

- [Descripción del proyecto](#1-descripción-del-proyecto)
- [Funcionalidades](#2-funcionalidades)
- [Tecnologías](#3-tecnologías)
- [Arquitectura del sistema](#4-arquitectura-del-sistema)
- [Requisitos previos](#5-requisitos-previos)
- [Instalación y ejecución](#6-instalación-y-ejecución)
- [Verificación del sistema](#7-verificación-del-sistema)
- [API REST](#8-api-rest)
- [Apagado y reinicio](#9-apagado-y-reinicio)
- [Solución de problemas](#10-solución-de-problemas)
- [Pruebas de rendimiento](#11-pruebas-de-rendimiento)
- [Estructura del repositorio](#12-estructura-del-repositorio)
- [Integrantes del equipo](#13-integrantes-del-equipo)
- [Estrategia de colaboración](#14-estrategia-de-colaboración)
- [Integración continua](#15-integración-continua)
- [Evidencias](#16-evidencias)
- [Limitaciones y mejoras futuras](#17-limitaciones-y-mejoras-futuras)

---

## 1. Descripción del proyecto

El Sistema de Búsqueda y Administración de Documentos Empresariales es una aplicación web desarrollada para registrar, indexar, consultar y analizar información documental mediante Elasticsearch como motor NoSQL.

La solución integra una interfaz web desarrollada con React, servicios REST mediante FastAPI y una infraestructura NoSQL administrada mediante Docker Compose y Kibana.

El proyecto demuestra la aplicación de conceptos de modelado documental, índices invertidos, Query DSL, agregaciones, administración de bases de datos NoSQL y evaluación del rendimiento.

---

## 2. Funcionalidades

### Gestión documental

- [x] Registro de documentos empresariales.
- [x] Indexación de documentos JSON.
- [x] Consulta de documentos.
- [x] Actualización de documentos mediante API REST.
- [x] Eliminación de documentos mediante API REST.

### Motor de búsqueda

- [x] Búsquedas por palabras clave.
- [x] Búsquedas mediante expresiones textuales.
- [x] Búsqueda de texto completo.
- [x] Filtros por categoría.
- [x] Filtros por responsable.
- [x] Filtros por rango de fechas.
- [x] Combinación de criterios de filtrado.

### Estadísticas

- [x] Cantidad total de documentos.
- [x] Versión promedio documental.
- [x] Distribución por departamento.
- [x] Distribución por categoría.
- [x] Distribución por tipo de documento.
- [x] Distribución por responsable.
- [x] Distribución por etiquetas.
- [x] Distribución mensual de documentos.

### Administración y evaluación

- [x] Configuración de índices y mappings.
- [x] Administración mediante Kibana.
- [x] Validación funcional del CRUD.
- [x] Pruebas con 1.000 documentos.
- [x] Pruebas con 10.000 documentos.
- [x] Pruebas con 100.000 documentos.

---

## 3. Tecnologías

| Componente | Tecnología |
|---|---|
| Motor NoSQL | Elasticsearch 8.15.0 |
| Administración | Kibana 8.15.0 |
| Backend | Python + FastAPI |
| Servidor backend | Uvicorn |
| Frontend | React + Vite |
| Validación de datos | Pydantic |
| Infraestructura | Docker Compose |
| Comunicación | API REST / JSON |
| Control de versiones | Git + GitHub |
| Integración continua | GitHub Actions |
| Pruebas backend | Pytest |
| Pruebas frontend | Vitest |
| Calidad de código Python | Ruff |
| Calidad de código JavaScript | ESLint |
| Entorno de desarrollo | Visual Studio Code |

---

## 4. Arquitectura del sistema

El sistema se organiza mediante seis capas:

| Capa | Responsabilidad |
|---|---|
| 1. Presentación | Interfaz web mediante React y Vite. |
| 2. API y comunicación | Servicios REST mediante FastAPI. |
| 3. Lógica de negocio | Procesamiento de operaciones documentales. |
| 4. Persistencia NoSQL | Almacenamiento e indexación mediante Elasticsearch. |
| 5. Distribución y disponibilidad | Configuración de nodos, shards y réplicas. |
| 6. Administración y monitoreo | Gestión de índices, consultas y administración mediante Kibana. |

### Arquitectura general

```mermaid
flowchart TD
    U[Usuario] --> F[Frontend React + Vite]
    F <-->|HTTP / JSON| B[Backend FastAPI]
    B <--> S[Servicios de negocio]
    S <--> E[Elasticsearch]
    K[Kibana] <--> E
    E <--> V[(Volumen persistente)]

    subgraph Docker Compose
        E
        K
        V
    end
```

### Puertos utilizados

| Servicio | Puerto | Dirección |
|---|---:|---|
| Frontend | 5173 | http://localhost:5173 |
| Backend | 8000 | http://127.0.0.1:8000 |
| Swagger UI | 8000 | http://127.0.0.1:8000/docs |
| Elasticsearch | 9200 | http://localhost:9200 |
| Kibana | 5601 | http://localhost:5601 |

> Elasticsearch y Kibana se ejecutan mediante Docker Compose. El backend y el frontend se ejecutan directamente en el equipo anfitrión.

---

## 5. Requisitos previos

Antes de ejecutar el proyecto, instalar las siguientes herramientas:

| Herramienta | Requisito | Descarga |
|---|---|---|
| Git | Instalado y disponible en PATH | [Descargar](https://git-scm.com/downloads) |
| Docker Desktop | Docker Compose y motor Linux/WSL2 | [Descargar](https://www.docker.com/products/docker-desktop/) |
| Python | Versión 3.12 recomendada | [Descargar](https://www.python.org/downloads/) |
| Node.js | 22.13+ de la serie 22 o Node.js 24 LTS | [Descargar](https://nodejs.org/) |
| Visual Studio Code | Recomendado | [Descargar](https://code.visualstudio.com/) |

### Verificar las instalaciones

Abrir PowerShell y ejecutar:

```powershell
git --version
docker version
docker compose version
python --version
node --version
npm --version
```

> [!IMPORTANT]
> Antes de continuar, abrir Docker Desktop y verificar que su motor se encuentre ejecutándose correctamente.

---

## 6. Instalación y ejecución

Los siguientes pasos permiten ejecutar el sistema desde cero en una computadora con Windows y PowerShell.

### Paso 1. Clonar el repositorio

```powershell
git clone https://github.com/Wilmer2003/Sistema-Busqueda-Documentos-Empresariales.git
```

Ingresar al proyecto:

```powershell
cd Sistema-Busqueda-Documentos-Empresariales
```

Abrir en Visual Studio Code:

```powershell
code .
```

Si el repositorio ya está clonado:

```powershell
git status
git switch main
git pull --ff-only origin main
```

Resolver cualquier cambio local pendiente antes de actualizar el repositorio.

### Paso 2. Configurar variables de entorno

Desde la raíz del proyecto:

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

Verificar que las variables de entorno locales correspondan a:

```dotenv
ELASTICSEARCH_URL=http://localhost:9200
ELASTICSEARCH_INDEX=documentos_empresariales
API_HOST=127.0.0.1
API_PORT=8000
CORS_ORIGINS=http://localhost:5173
```

> [!WARNING]
> Los archivos `.env` no deben subirse al repositorio. No publicar credenciales ni información sensible.

### Paso 3. Levantar Elasticsearch y Kibana

**Terminal 1 — Infraestructura NoSQL**

Desde la raíz del proyecto:

```powershell
docker compose up -d
```

Verificar los contenedores:

```powershell
docker compose ps
```

Los servicios correspondientes a Elasticsearch y Kibana deben encontrarse ejecutándose.

Verificar Elasticsearch:

```powershell
curl.exe -f http://localhost:9200
```

Acceder a Kibana:

- http://localhost:5601

### Paso 4. Crear el índice documental

El índice principal del sistema se denomina:

```text
documentos_empresariales
```

Antes de crearlo, comprobar si existe:

```powershell
curl.exe -I http://localhost:9200/documentos_empresariales
```

Si devuelve `404 Not Found`, ejecutar desde la raíz del proyecto:

```powershell
curl.exe -X PUT "http://localhost:9200/documentos_empresariales" -H "Content-Type: application/json" --data-binary "@elasticsearch/mappings/documentos_mapping.json"
```

Si devuelve `200 OK`, el índice ya existe y no es necesario crearlo nuevamente.

Desde Kibana, ingresar a **Dev Tools** y ejecutar:

```json
GET /_cat/indices/documentos_empresariales?v
```

Verificar el mapping:

```json
GET /documentos_empresariales/_mapping
```

> [!NOTE]
> En una instalación nueva, el índice estará vacío. Los documentos almacenados en otras computadoras no se transfieren automáticamente al clonar el repositorio.

### Paso 5. Ejecutar el backend

**Terminal 2 — Backend FastAPI**

Abrir una nueva terminal desde la raíz del repositorio:

```powershell
cd backend
```

Crear un entorno virtual:

```powershell
python -m venv .venv
```

Activar el entorno virtual:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instalar las dependencias:

```powershell
python -m pip install -r requirements.txt
```

Configurar las variables de entorno para la sesión:

```powershell
$env:ELASTICSEARCH_URL = "http://localhost:9200"
$env:ELASTICSEARCH_INDEX = "documentos_empresariales"
$env:API_HOST = "127.0.0.1"
$env:API_PORT = "8000"
$env:CORS_ORIGINS = "http://localhost:5173"
```

Iniciar FastAPI:

```powershell
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Verificar el backend mediante:

- **Swagger UI:** http://127.0.0.1:8000/docs
- **Health:** http://127.0.0.1:8000/health

Respuesta esperada del endpoint Health:

```json
{
  "estado": "ok",
  "elasticsearch": "conectado"
}
```

> Mantener esta terminal abierta mientras se utiliza el sistema.

### Paso 6. Ejecutar el frontend

**Terminal 3 — Frontend React + Vite**

Abrir otra terminal desde la raíz del repositorio:

```powershell
cd frontend
```

Instalar las dependencias:

```powershell
npm ci
```

Crear el archivo de configuración:

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

Verificar que `frontend/.env` contenga:

```dotenv
VITE_API_URL=http://127.0.0.1:8000
```

Iniciar el servidor de desarrollo:

```powershell
npm run dev
```

Si existen problemas relacionados con caracteres especiales en la ruta del proyecto, utilizar:

```powershell
node ".\node_modules\vite\bin\vite.js" --host localhost --strictPort
```

> Mantener esta terminal abierta mientras se utiliza la aplicación.

### Paso 7. Acceder al sistema

Una vez iniciados todos los servicios, abrir:

**http://localhost:5173**

La aplicación se encuentra lista para registrar documentos, realizar búsquedas, aplicar filtros y consultar estadísticas.

---

## 7. Verificación del sistema

### Lista de comprobación

- [ ] Docker Desktop se encuentra ejecutándose.
- [ ] Elasticsearch responde en el puerto 9200.
- [ ] Kibana responde en el puerto 5601.
- [ ] El índice `documentos_empresariales` existe.
- [ ] FastAPI responde en el puerto 8000.
- [ ] El endpoint `/health` confirma la conexión.
- [ ] El frontend responde en el puerto 5173.

### Demostración funcional

1. Ingresar a la aplicación web.
2. Seleccionar **Registrar documento**.
3. Completar los campos del formulario.
4. Registrar el documento.
5. Buscarlo mediante una palabra de su título.
6. Aplicar filtros por categoría, responsable o fecha.
7. Ingresar al módulo de estadísticas.
8. Comprobar que el documento aparece en las distribuciones.

### Verificación desde Kibana

```json
GET /documentos_empresariales/_count
```

```json
GET /documentos_empresariales/_search
{
  "query": {
    "match_all": {}
  }
}
```

---

## 8. API REST

La documentación interactiva de la API se encuentra disponible en:

**http://127.0.0.1:8000/docs**

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/health` | Verificar el estado del sistema. |
| POST | `/api/v1/documentos` | Registrar un documento. |
| GET | `/api/v1/documentos/buscar` | Buscar documentos. |
| GET | `/api/v1/documentos/{doc_id}` | Obtener un documento. |
| PUT | `/api/v1/documentos/{doc_id}` | Actualizar un documento. |
| DELETE | `/api/v1/documentos/{doc_id}` | Eliminar un documento. |
| GET | `/api/v1/estadisticas` | Obtener estadísticas documentales. |

### Resultados de las pruebas CRUD

| Operación | Código HTTP obtenido | Estado |
|---|---:|---|
| Registro | 201 Created | ✅ Validado |
| Lectura | 200 OK | ✅ Validado |
| Actualización | 200 OK | ✅ Validado |
| Eliminación | 204 No Content | ✅ Validado |
| Consulta posterior a la eliminación | 404 Not Found | ✅ Validado |

---

## 9. Apagado y reinicio

### Detener el frontend

En la terminal correspondiente, presionar:

```text
Ctrl + C
```

### Detener el backend

En la terminal correspondiente, presionar:

```text
Ctrl + C
```

Desactivar el entorno virtual:

```powershell
deactivate
```

### Detener Elasticsearch y Kibana

Desde la raíz del repositorio:

```powershell
docker compose down
```

Verificar los contenedores:

```powershell
docker ps
```

Verificar que el volumen persistente se conserva:

```powershell
docker volume ls
```

> [!CAUTION]
> No ejecutar `docker compose down -v` si se desea conservar los documentos almacenados en Elasticsearch. El parámetro `-v` elimina los volúmenes asociados al proyecto.

### Volver a ejecutar el sistema

Si las dependencias ya están instaladas, no es necesario repetir todo el procedimiento de instalación.

**Terminal 1 — Docker**

```powershell
docker compose up -d
```

**Terminal 2 — Backend**

Desde la raíz:

```powershell
cd backend
.\.venv\Scripts\Activate.ps1

$env:ELASTICSEARCH_URL = "http://localhost:9200"
$env:ELASTICSEARCH_INDEX = "documentos_empresariales"
$env:API_HOST = "127.0.0.1"
$env:API_PORT = "8000"
$env:CORS_ORIGINS = "http://localhost:5173"

python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

**Terminal 3 — Frontend**

Desde la raíz:

```powershell
cd frontend
node ".\node_modules\vite\bin\vite.js" --host localhost --strictPort
```

Abrir nuevamente:

**http://localhost:5173**

---

## 10. Solución de problemas

### Docker no inicia

Verificar que Docker Desktop esté abierto y que el motor se encuentre disponible:

```powershell
docker info
```

### Elasticsearch o Kibana no responden

```powershell
docker compose ps
docker compose logs --tail 100 elasticsearch
docker compose logs --tail 100 kibana
```

Esperar a que los servicios finalicen su inicialización.

### PowerShell no permite activar el entorno virtual

Ejecutar:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Volver a activar:

```powershell
.\.venv\Scripts\Activate.ps1
```

Este cambio se aplica únicamente a la sesión actual.

### Error al ejecutar npm run dev

En Windows, las rutas que contienen caracteres especiales como `&` pueden provocar errores al iniciar Vite.

Alternativa:

```powershell
node ".\node_modules\vite\bin\vite.js" --host localhost --strictPort
```

También se recomienda utilizar rutas simples, por ejemplo:

```text
D:\Proyectos\Sistema-Busqueda
```

### El índice ya existe

No volver a crear ni eliminar el índice.

Verificarlo mediante Kibana:

```json
GET /_cat/indices?v
```

### El frontend no conecta con el backend

Verificar:

- Que FastAPI esté ejecutándose.
- Que Elasticsearch esté disponible.
- Que el endpoint `/health` responda correctamente.
- Que `VITE_API_URL` apunte al puerto 8000.
- Que el origen del frontend esté permitido mediante CORS.

### Puerto ocupado

Verificar los procesos asociados al puerto:

```powershell
netstat -ano | findstr :8000
netstat -ano | findstr :5173
```

Identificar el proceso antes de detenerlo o modificar la configuración.

---

## 11. Pruebas de rendimiento

Se realizaron pruebas sobre un índice independiente denominado:

```text
documentos_rendimiento
```

Los documentos fueron generados automáticamente mediante PowerShell y cargados utilizando la API Bulk de Elasticsearch.

### Metodología

| Parámetro | Configuración |
|---|---|
| Escenarios | 1.000, 10.000 y 100.000 documentos |
| Consultas evaluadas | Palabra, frase, filtro y agregación |
| Calentamiento | 3 ejecuciones por consulta y escenario |
| Mediciones | 20 por consulta y escenario |
| Total de mediciones | 240 |
| Nodos Elasticsearch | 1 |
| Shards primarios | 1 |
| Réplicas | 0 |
| Memoria heap | 512 MB |

### Resultados obtenidos

Tiempos internos promedio de Elasticsearch:

| Consulta | 1.000 documentos | 10.000 documentos | 100.000 documentos |
|---|---:|---:|---:|
| Palabra | 1,50 ms | 1,10 ms | 1,40 ms |
| Frase | 1,40 ms | 1,25 ms | 2,40 ms |
| Filtro | 1,05 ms | 0,75 ms | 1,20 ms |
| Agregación | 0,75 ms | 0,35 ms | 1,05 ms |

Todos los tiempos internos promedio fueron inferiores a 3 ms en los escenarios evaluados.

> [!NOTE]
> Las pruebas utilizaron datos sintéticos y consultas secuenciales. Los resultados corresponden a la métrica interna `took` de Elasticsearch y no representan la latencia completa de la aplicación ni un escenario de producción.

---

## 12. Estructura del repositorio

Organización general de los componentes del proyecto:

```text
Sistema-Busqueda-Documentos-Empresariales/
│
├── .github/
│   ├── workflows/
│   └── pull_request_template.md
│
├── backend/
│   ├── app/
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── README.md
│
├── elasticsearch/
│   ├── mappings/
│   │   └── documentos_mapping.json
│   └── queries/
│
├── docs/
│   └── evidencias/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## 13. Integrantes del equipo

| N.º | Integrante | Responsabilidad |
|---:|---|---|
| 1 | SILVA LOPEZ, WILMER ZOILO | Coordinación, GitHub e integración. |
| 2 | ALFARO VILLANUEVA, CRISTHIAN ALEJANDRO | Elasticsearch y modelado de datos. |
| 3 | URCIA HUAMANCHUMO, JEFFRI AIMAR | Backend y API REST. |
| 4 | VENEGAS AGUIRRE, JOSE DAVID | Motor de búsqueda y Query DSL. |
| 5 | VERGARA LOPEZ, JUNIOR MANUEL | Frontend e interfaz web. |
| 6 | SALINAS CASTRILLON, SEBASTIAN EMMANUEL | Administración, pruebas y rendimiento. |

---

## 14. Estrategia de colaboración

El desarrollo colaborativo se organiza mediante Git, GitHub, ramas independientes y Pull Requests.

### Rama principal

```text
main
```

Contiene la versión integrada del sistema.

### Ramas de trabajo definidas

| Integrante | Rama |
|---|---|
| Wilmer | `feature/wilmer-integracion` |
| Cristhian | `feature/cristhian-elasticsearch` |
| Jeffri | `feature/jeffri-backend` |
| Jose David | `feature/jose-busquedas` |
| Junior | `feature/junior-frontend` |
| Sebastian | `feature/sebastian-testing` |

### Flujo de colaboración

```mermaid
flowchart LR
    A[Rama feature] --> B[Commit y Push]
    B --> C[Pull Request]
    C --> D[Validaciones CI]
    D --> E[Revisión]
    E --> F[Merge a main]
```

### Normas del equipo

- Mantener actualizado el repositorio.
- Respetar las responsabilidades asignadas.
- Utilizar commits descriptivos.
- Revisar los cambios antes de integrarlos.
- Resolver conflictos antes de realizar un merge.
- No publicar credenciales ni archivos `.env`.
- Evitar subir dependencias y archivos temporales.
- Documentar los cambios importantes.
- Probar las funcionalidades antes de integrarlas.

---

## 15. Integración continua

La estrategia de integración continua contempla GitHub Actions para automatizar las validaciones del proyecto.

| Componente | Herramienta | Finalidad |
|---|---|---|
| Backend | Ruff | Análisis estático de código. |
| Backend | Pytest | Pruebas automatizadas. |
| Frontend | ESLint | Calidad del código JavaScript. |
| Frontend | Vitest | Pruebas automatizadas. |
| Frontend | Vite Build | Verificación de compilación. |

Los resultados de las ejecuciones pueden consultarse desde la pestaña **Actions** del repositorio.

### Validaciones locales del backend

Desde `backend/`, con el entorno virtual activado:

```powershell
python -m ruff check .
python -m pytest
```

### Validaciones locales del frontend

Desde `frontend/`:

```powershell
npx eslint .
npx vitest run
npm run build
```

---

## 16. Evidencias

Las evidencias del desarrollo y las pruebas se encuentran organizadas en:

```text
docs/evidencias/
```

### Interfaz de búsqueda

![Interfaz de búsqueda](docs/evidencias/23_evidencia-busqueda.png)

### Registro de documentos

![Registro documental](docs/evidencias/25_evidencia-registro.png)

### Panel de estadísticas

![Panel de estadísticas](frontend/evidencia-estadisticas.png)

### Diseño adaptable

[Visualizar evidencia de interfaz móvil](docs/evidencias/24_evidencia-movil.png)

### Documentación complementaria

- [Documentación del frontend](frontend/README.md)
- [Mapping de Elasticsearch](elasticsearch/mappings/documentos_mapping.json)
- [Consultas Query DSL](elasticsearch/queries/)
- [Evidencias del proyecto](docs/evidencias/)

---

## 17. Limitaciones y mejoras futuras

### Limitaciones actuales

- Entorno de ejecución local.
- Configuración de Elasticsearch con un único nodo.
- Ausencia de réplicas para alta disponibilidad.
- Seguridad de Elasticsearch desactivada para desarrollo.
- Pruebas realizadas con documentos sintéticos.
- Ausencia de pruebas de carga concurrente.

### Mejoras futuras

- [ ] Implementar autenticación y autorización.
- [ ] Incorporar control de acceso mediante roles.
- [ ] Implementar un clúster distribuido de Elasticsearch.
- [ ] Configurar shards réplica.
- [ ] Incorporar carga automática de archivos PDF y Word.
- [ ] Implementar búsqueda semántica y vectorial.
- [ ] Automatizar respaldos y recuperación de datos.
- [ ] Realizar pruebas de usuarios concurrentes.
- [ ] Desplegar el sistema en infraestructura cloud.

---

<div align="center">

### 🎓 Universidad Privada Antenor Orrego

**Ingeniería de Sistemas e Inteligencia Artificial**

**Sistemas de Gestión de Bases de Datos — Grupo 01**

Trabajo Final NoSQL | 2026

Desarrollado colaborativamente por los integrantes del equipo.

</div>