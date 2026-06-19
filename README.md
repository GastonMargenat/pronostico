# 🌦️ Pronóstico

API REST desarrollada en Java con Spring Boot para consultar información meteorológica a partir de modelos numéricos del Servicio Meteorológico Nacional (SMN).

La aplicación obtiene coordenadas geográficas de localidades argentinas mediante servicios públicos, descarga archivos NetCDF generados por el modelo WRF y extrae información meteorológica para una ubicación específica.

---

## 🚀 Características

- Consulta de localidades de Argentina.
- Obtención automática de coordenadas geográficas (latitud y longitud).
- Descarga automática de archivos meteorológicos WRF.
- Lectura y procesamiento de archivos NetCDF.
- Extracción de datos de precipitación para coordenadas específicas.
- Tareas programadas para actualización automática de modelos.
- Reintentos automáticos ante fallas de descarga.
- Limpieza automática de archivos antiguos.
- API REST lista para integrarse con aplicaciones web, móviles o asistentes de IA.

---

## 🏗️ Arquitectura

```text
┌─────────────────┐
│ Cliente REST    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Spring Boot API │
└────────┬────────┘
         │
         ├──────────────────────┐
         ▼                      ▼
┌─────────────────┐    ┌─────────────────┐
│ API Localidades │    │ Archivos WRF    │
│ datos.gob.ar    │    │ NetCDF (SMN)    │
└────────┬────────┘    └────────┬────────┘
         │                      │
         └──────────┬───────────┘
                    ▼
          ┌─────────────────┐
          │ Procesamiento   │
          │ Meteorológico   │
          └─────────────────┘
```

---

## 🛠️ Tecnologías utilizadas

- Java 17+
- Spring Boot
- Maven
- NetCDF Java Library
- Scheduled Tasks (@Scheduled)
- REST APIs
- Docker
- SLF4J / Logback

---

## 📦 Instalación

### Clonar repositorio

```bash
git clone https://github.com/usuario/pronostico.git

cd pronostico
```

### Compilar

```bash
mvn clean install
```

### Ejecutar

```bash
mvn spring-boot:run
```

O bien:

```bash
java -jar target/pronostico.jar
```

---

## 🐳 Docker

### Construir imagen

```bash
docker build -t pronostico .
```

### Ejecutar contenedor

```bash
docker run -p 8080:8080 pronostico
```

---

## ⚙️ Configuración

Las propiedades principales pueden configurarse en:

```properties
application.properties
```

Ejemplo:

```properties
server.port=8080

wrf.download.path=/data/wrf

wrf.download.url=https://servidor-modelo.com

logging.level.com.pronostico=INFO
```

---

## 📡 Endpoints

### Obtener pronóstico por localidad

```http
GET /api/pronostico?localidad=Adrogue
```

Respuesta:

```json
{
  "localidad": "Adrogue",
  "latitud": -34.80,
  "longitud": -58.38,
  "precipitacion": 12.4,
  "unidad": "mm"
}
```

---

### Obtener información de una localidad

```http
GET /api/localidades/{nombre}
```

---

## ⏰ Procesos Programados

La aplicación ejecuta tareas automáticas para:

### Descarga de modelos

- Descarga periódica de archivos WRF.
- Reintentos automáticos para archivos fallidos.

### Limpieza

Eliminación automática de archivos antiguos para optimizar espacio de almacenamiento.

---

## 📂 Estructura del Proyecto

```text
src
├── main
│   ├── java
│   │   ├── controller
│   │   ├── service
│   │   ├── scheduler
│   │   ├── repository
│   │   ├── model
│   │   └── config
│   └── resources
│       └── application.properties
└── test
```

---

## 🧪 Tests

Ejecutar pruebas:

```bash
mvn test
```

---

## 📈 Futuras Mejoras

- [ ] Temperatura
- [ ] Humedad relativa
- [ ] Velocidad del viento
- [ ] Sensación térmica
- [ ] Caché de consultas
- [ ] Integración con IA conversacional
- [ ] Dashboard web
- [ ] Mapas interactivos

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas.

1. Crear un Fork.
2. Crear una rama de trabajo.
3. Realizar cambios.
4. Abrir un Pull Request.

---

## 📄 Uso

Proyecto desarrollado con fines educativos y de investigación.

Para cualquier reutilización o distribución, contactar al autor.

---

## 👨‍💻 Autor

**Gastón Alejandro Margenat**

Desarrollado como proyecto de procesamiento meteorológico utilizando datos públicos y modelos numéricos de predicción.
