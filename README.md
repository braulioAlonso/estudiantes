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

# Despliegue 
Ejecutar el servicio en modo producción

Utilizar Uvicorn para iniciar la aplicación FastAPI en el puerto 80:

    uvicorn main:app --host 0.0.0.0 --port 80

En sistemas donde el puerto 80 requiere permisos especiales, se puede utilizar el puerto 8000 para las pruebas locales:

    uvicorn main:app --host 0.0.0.0 --port 8000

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

## Consultar estudiante por id
GET /students/1
Response: 
{
    "id": 1,
    "name": "Braulio",
    "age": 20
}
