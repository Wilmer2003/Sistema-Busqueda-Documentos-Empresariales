Sistema de Búsqueda y Administración de Documentos Empresariales
Curso: Sistemas de Gestión de Bases de Datos (SGBD) — UPAO
Grupo: 1 | Proyecto: Trabajo Final NoSQL
Motor NoSQL: Elasticsearch 8.15.0
Estado: Sistema implementado y validado en entorno local.
1. Descripción
Aplicación web para registrar, indexar, consultar, actualizar, eliminar y analizar documentos empresariales. Integra React, FastAPI y Elasticsearch; utiliza Kibana para administración y Docker Compose para la infraestructura NoSQL.
- Registro y consulta de documentos, búsquedas textuales y por frases, filtros por categoría, responsable y fecha.
- Panel de estadísticas por departamento, categoría, tipo, responsable, etiquetas y mes; total y versión promedio.
- API REST con operaciones CRUD verificadas mediante Swagger.
- Pruebas de rendimiento con 1.000, 10.000 y 100.000 documentos sintéticos en un índice independiente.
2. Inicio rápido (Windows / PowerShell)
2.1. Requisitos
Herramienta	Referencia
Git	Instalado y disponible en PATH
Docker Desktop	Con Docker Compose y motor Linux/WSL2 operativo
Python	3.12 (entorno probado: 3.12.10)
Node.js y npm	Node.js 22.13+ de la serie 22 o 24 LTS
Visual Studio Code	Recomendado


Instalar las herramientas desde sus sitios oficiales: Git, Docker Desktop, Python, Node.js y VS Code.

Abrir Docker Desktop y esperar a que el motor esté listo. Verificar en PowerShell:
git --version
docker version
docker compose version
python --version
node --version
npm --version
Se necesitan los puertos locales 9200, 5601, 8000 y 5173 libres. La primera instalación requiere internet. Se recomienda una ruta sin caracteres especiales, por ejemplo D:\Proyectos.
2.2. Clonar o actualizar el repositorio
Primera instalación, desde una carpeta de trabajo:
git clone https://github.com/Wilmer2003/Sistema-Busqueda-Documentos-Empresariales.git
cd Sistema-Busqueda-Documentos-Empresariales
Si ya está clonado, abrir la raíz existente y ejecutar:
git status
git switch main
git pull --ff-only origin main
Si hay cambios locales o conflictos, resolverlos antes de continuar; no descartar archivos sin revisarlos.
2.3. Configurar el entorno
Desde la raíz:
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
Get-Content .env
Verificar los valores locales (no publicar credenciales):
ELASTICSEARCH_URL=http://localhost:9200
ELASTICSEARCH_INDEX=documentos_empresariales
API_HOST=127.0.0.1
API_PORT=8000
CORS_ORIGINS=http://localhost:5173
Los pasos del backend también establecen estas variables explícitamente en su terminal para evitar depender del directorio desde el que se cargue .env.
2.4. Terminal 1 — Elasticsearch y Kibana
Desde la raíz del repositorio:
docker compose up -d
docker compose ps
Esperar a que Elasticsearch esté saludable y Kibana termine de iniciar. Comprobar:
curl.exe -f http://localhost:9200
Abrir Kibana en el navegador: http://localhost:5601.
2.5. Crear el índice (solo si no existe)
Desde la misma terminal, en la raíz:
$url = "http://localhost:9200/documentos_empresariales"
curl.exe -s -o NUL -w "%{http_code}" -I $url
Si devuelve 404, crear el índice con el mapping del repositorio:
curl.exe --fail-with-body -X PUT "http://localhost:9200/documentos_empresariales" -H "Content-Type: application/json" --data-binary "@elasticsearch/mappings/documentos_mapping.json"
Si devuelve 200, el índice ya existe: omitir la creación para conservar los datos. Si devuelve otro código o no responde, revisar Docker y Elasticsearch antes de continuar.

Verificar desde PowerShell:
curl.exe "http://localhost:9200/_cat/indices/documentos_empresariales?v"
curl.exe "http://localhost:9200/documentos_empresariales/_count"
Una instalación nueva tendrá cero documentos. Los datos locales de otro integrante no se copian al clonar Git. Para la demostración, registrar documentos ficticios desde la interfaz.
2.6. Terminal 2 — Backend FastAPI
Abrir otra terminal PowerShell desde la raíz del repositorio:
cd backend
if (-not (Test-Path .venv)) { python -m venv .venv }
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

$env:ELASTICSEARCH_URL = "http://localhost:9200"
$env:ELASTICSEARCH_INDEX = "documentos_empresariales"
$env:API_HOST = "127.0.0.1"
$env:API_PORT = "8000"
$env:CORS_ORIGINS = "http://localhost:5173"

.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
Se invoca directamente el Python del entorno virtual para no depender de la política de ejecución de scripts de PowerShell. Mantener esta terminal abierta.

Verificar en el navegador:
- Salud: http://127.0.0.1:8000/health (HTTP 200; Elasticsearch conectado).
- Swagger: http://127.0.0.1:8000/docs.
2.7. Terminal 3 — Frontend React
Abrir otra terminal PowerShell desde la raíz:
cd frontend
npm ci
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
Comprobar que frontend/.env contiene:
VITE_API_URL=http://127.0.0.1:8000
Iniciar:
npm run dev
Si la ruta de Windows contiene & y npm falla al ejecutar Vite, usar esta alternativa desde frontend/ (validada en el equipo de integración):
node ".\node_modules\vite\bin\vite.js" --host localhost --strictPort
Abrir http://localhost:5173 y mantener la terminal abierta. Si se cambia el archivo .env, reiniciar Vite. Usar exactamente el origen configurado en CORS_ORIGINS.
2.8. Verificar los servicios
Servicio	Dirección
Aplicación web	http://localhost:5173
API / Health	http://127.0.0.1:8000/health
Swagger UI	http://127.0.0.1:8000/docs
Elasticsearch	http://localhost:9200
Kibana	http://localhost:5601


La aplicación está lista cuando los cuatro servicios funcionan y Health confirma la conexión.
3. Demostración funcional
Registrar un documento ficticio desde Nuevo documento. Ejemplo:
Campo	Valor
Título	Informe financiero de prueba
Contenido	Informe de presupuesto, contratos y proveedores del primer trimestre.
Resumen	Evaluación financiera trimestral.
Departamento	contabilidad
Categoría	finanzas
Responsable	Juan Perez
Tipo de documento	informe
Etiquetas	presupuesto, finanzas, trimestre
Fecha de creación	Seleccionar una fecha de prueba


Buscar contratos o primer trimestre, aplicar los filtros correspondientes y abrir Estadísticas. El total debe reflejar los registros existentes. Desde Swagger se pueden probar GET, PUT y DELETE con un documento temporal; no eliminar documentos ajenos.

En Kibana, abrir Dev Tools y ejecutar:
GET /documentos_empresariales/_count
GET /documentos_empresariales/_mapping
GET /_cat/shards/documentos_empresariales?v
4. Apagado seguro y reinicio
1. En las terminales de frontend y backend, presionar Ctrl+C. Si se activó manualmente un entorno virtual, ejecutar deactivate.
2. Desde la raíz, en la terminal principal:
docker compose down
docker compose ps
docker volume ls
docker compose down conserva el volumen es_data (su nombre efectivo incluye el prefijo del proyecto Compose). No usar docker compose down -v ni eliminar el volumen, pues se perderían los datos locales. Mantener la misma raíz/nombre de proyecto Compose al reiniciar.

Para volver a ejecutar el sistema, abrir Docker Desktop, ejecutar docker compose up -d, verificar el índice y repetir los comandos de inicio del backend y frontend en sus terminales. No es necesario recrear el entorno virtual ni reinstalar dependencias si no cambiaron; después de actualizar el repositorio, revisar los archivos de dependencias y reinstalar cuando corresponda.
5. Solución de problemas
Problema	Solución
Docker no responde	Abrir Docker Desktop y comprobar docker version.
Elasticsearch o Kibana no inicia	Revisar docker compose ps y docker compose logs --tail=100 elasticsearch kibana.
Índice inexistente	Ejecutar el paso 2.5.
Índice ya existente	No recrearlo; verificar mapping y conteo.
Python o npm no reconocido	Instalar la herramienta y reabrir la terminal.
npm falla en una ruta con &	Usar la ejecución directa de Vite descrita en 2.7.
Frontend no conecta con API	Revisar Health, VITE_API_URL, CORS_ORIGINS y reiniciar los servicios tras cambios.
Puerto ocupado	Identificar el proceso con Get-NetTCPConnection -LocalPort 5173,8000,9200,5601 -State Listen; detener únicamente el proceso propio o ajustar toda la configuración relacionada.
Datos no aparecen en otra PC	Git no transporta el volumen Docker; registrar datos de demostración en la nueva instalación.


6. Arquitectura y tecnologías
Capa	Implementación
Presentación	React + Vite
API y comunicación	FastAPI, HTTP y JSON
Lógica de negocio	Servicios Python y esquemas de datos
Persistencia NoSQL	Elasticsearch, mapping, Query DSL
Distribución y disponibilidad	Un nodo, un shard primario y cero réplicas en el entorno local
Administración y monitoreo	Kibana, Dev Tools y consultas de administración


Docker Compose ejecuta Elasticsearch y Kibana 8.15.0; Python/Uvicorn y Node.js/Vite se ejecutan en el anfitrión. Elasticsearch utiliza un volumen persistente y heap de 512 MB en la configuración evaluada.
Navegador -> React/Vite -> FastAPI -> Elasticsearch
                                      ^
                                      |
                                    Kibana
Seguridad: configuración académica local, con seguridad de Elasticsearch desactivada. No publicar los puertos de Elasticsearch, Kibana ni la API en internet. Restringir el acceso a una red confiable; para producción se requieren autenticación, autorización y TLS. El estado GREEN de un índice sin réplicas no implica alta disponibilidad.
7. API REST
Método	Ruta	Función
GET	/health	Estado y conectividad
POST	/api/v1/documentos	Registrar
GET	/api/v1/documentos/buscar	Buscar y filtrar
GET	/api/v1/documentos/{doc_id}	Obtener por identificador
PUT	/api/v1/documentos/{doc_id}	Actualizar
DELETE	/api/v1/documentos/{doc_id}	Eliminar
GET	/api/v1/estadisticas	Obtener agregaciones


Consultar Swagger para los parámetros y esquemas vigentes.
8. Estructura principal del repositorio
Sistema-Busqueda-Documentos-Empresariales/
├── .github/              # Automatización y colaboración
├── backend/              # FastAPI, dependencias y pruebas
│   ├── app/
│   ├── tests/
│   └── requirements.txt
├── frontend/             # React, Vite y pruebas
├── elasticsearch/
│   ├── mappings/
│   │   └── documentos_mapping.json
│   └── queries/
├── docs/                 # Documentación y evidencias
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
9. Pruebas y rendimiento
Se validaron el registro (201), lectura (200), actualización (200), eliminación (204) y consulta posterior del documento eliminado (404), además de búsquedas, filtros y estadísticas.

Las pruebas de rendimiento se realizaron sobre documentos_rendimiento, independiente de documentos_empresariales, con 20 mediciones por consulta y escenario y tres ejecuciones previas de calentamiento. Se midió took de Elasticsearch, no la latencia del frontend.
Consulta	1.000 docs	10.000 docs	100.000 docs
Palabra	1,50 ms	1,10 ms	1,40 ms
Frase	1,40 ms	1,25 ms	2,40 ms
Filtro	1,05 ms	0,75 ms	1,20 ms
Agregación	0,75 ms	0,35 ms	1,05 ms


Los resultados corresponden a datos sintéticos repetitivos, consultas secuenciales y un nodo; no demuestran rendimiento de producción ni escalabilidad distribuida. No es necesario cargar 100.000 documentos para ejecutar la aplicación.

Evidencias: [búsqueda](docs/evidencias/23_evidencia-busqueda.png) · [móvil](docs/evidencias/24_evidencia-movil.png) · [registro](docs/evidencias/25_evidencia-registro.png) · [estadísticas](frontend/evidencia-estadisticas.png).
10. Integrantes y responsabilidades
N.º	Integrante	Responsabilidad
1	SILVA LOPEZ, WILMER ZOILO	Coordinación, GitHub e integración
2	ALFARO VILLANUEVA, CRISTHIAN ALEJANDRO	Elasticsearch y modelado de datos
3	URCIA HUAMANCHUMO, JEFFRI AIMAR	Backend y API REST
4	VENEGAS AGUIRRE, JOSE DAVID	Motor de búsqueda y Query DSL
5	VERGARA LOPEZ, JUNIOR MANUEL	Frontend e interfaz web
6	SALINAS CASTRILLON, SEBASTIAN EMMANUEL	Administración, pruebas y rendimiento


La integración general es responsabilidad de todos, coordinada por Wilmer. La documentación y presentación corresponden al equipo completo.
11. Colaboración e integración continua
La estrategia del equipo utiliza ramas independientes y Pull Requests hacia main.
Integrante	Rama de trabajo prevista
Wilmer	feature/wilmer-integracion
Cristhian	feature/cristhian-elasticsearch
Jeffri	feature/jeffri-backend
Jose David	feature/jose-busquedas
Junior	feature/junior-frontend
Sebastian	feature/sebastian-testing


Reglas del equipo:
- Actualizar la rama de trabajo con los cambios de main antes de comenzar.
- No realizar cambios directamente en main; utilizar commits descriptivos y Pull Requests.
- Solicitar al menos una revisión de otro integrante y resolver conflictos y comentarios.
- Aprobar las validaciones automatizadas antes de integrar cambios.
- No modificar módulos ajenos sin coordinación ni subir credenciales, archivos .env, entornos virtuales, dependencias o archivos temporales.
- Documentar y probar los cambios antes de solicitar su integración.
La estrategia CI utiliza GitHub Actions y contempla Ruff y Pytest para el backend, ESLint, Vitest y compilación Vite para el frontend. Consultar .github/workflows/ci.yml y la pestaña Actions para verificar la configuración y resultados vigentes.
12. Alcance y trabajo futuro
El sistema se ejecuta localmente para la demostración académica. No dispone de despliegue público permanente. Como mejoras futuras se contemplan seguridad y control de acceso, extracción de contenido de archivos, respaldos, pruebas concurrentes y evaluación de un clúster con múltiples nodos y réplicas.
Grupo 1 — Sistemas de Gestión de Bases de Datos | UPAO | 2026