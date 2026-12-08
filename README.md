# Descripción servicio
API de Gestión de estudiantes desarrollado con FastAPI
Tecnologías utilizadas: Python, FastAPI, Uvicorn y Docker.

# Prerequisitos
Instalar Python 3.11 y pip.

Verificar la instalación con:

    python --version
    pip --version

Desde el directorio del proyecto, instalar las dependencias especificadas en el archivo requirements.txt:

    pip install -r requirements.txt

# Despliegue manual
Ejecutar el servicio en modo producción

Utilizar Uvicorn para iniciar la aplicación FastAPI en el puerto 80:

    uvicorn main:app --host 0.0.0.0 --port 80

En sistemas donde el puerto 80 requiere permisos especiales, se puede utilizar el puerto 8000 para las pruebas locales:

    uvicorn main:app --host 0.0.0.0 --port 8000

# Despliegue continuo (pipeline)

El proyecto implementa un pipeline de despliegue continuo utilizando GitHub Actions, Docker y Render.

Cada vez que se realiza un push a la rama main, GitHub Actions ejecuta automáticamente el workflow configurado en .github/workflows/deploy.yaml.

El workflow realiza una petición HTTP al Deploy Hook de Render, que obtiene el código actualizado, construye la imagen Docker y despliega una nueva versión de la aplicación.

La URL del Deploy Hook se almacena de forma segura mediante GitHub Actions Secrets.

# Aplicación desplegada

	API: https://estudiantes-z3cl.onrender.com
	
	Swagger: https://estudiantes-z3cl.onrender.com/docs

# Endpoints

## Añadir estudiante
POST /students/
Body:
{
    "id": 1,
    "name": "Braulio",
    "age": 20
}

Response:
{
    "id": 1,
    "name": "Braulio",
    "age": 20
}

## Consultar todos los estudiantes 
GET /students/

Response:
[
    {
        "id": 1,
        "name": "Braulio",
        "age": 20
    },
    {
        "id": 2,
        "name": "Alonso",
        "age": 22
    }
]

## Consultar estudiante por id
GET /students/1
Response: 
{
    "id": 1,
    "name": "Braulio",
    "age": 20
}

## Eliminar estudiante por id
DEL /students/1
Response: 
{
    "message": "Estudiante eliminado exitosamente"
}
