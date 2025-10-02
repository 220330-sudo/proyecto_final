# Aplicación Flask - Información Académica

Una aplicación Flask sencilla que muestra información académica básica.

## Características

- Aplicación Flask simple
- Template HTML con información académica
- Configuración Docker
- Pruebas unitarias con pytest
- CI/CD con GitHub Actions

## Estructura del Proyecto

```
mauricer/
├── app.py                 # Aplicación Flask principal
├── requirements.txt       # Dependencias de Python
├── Dockerfile            # Configuración de Docker
├── docker-compose.yml    # Orquestación de contenedores
├── templates/
│   └── index.html        # Template HTML
├── tests/
│   └── test_app.py       # Pruebas unitarias
└── .github/
    └── workflows/
        └── ci.yml        # Workflow de CI/CD
```

## Instalación y Uso

### Desarrollo Local

1. Instalar dependencias:
```bash
pip install -r requirements.txt
```

2. Ejecutar la aplicación:
```bash
python app.py
```

3. Abrir en el navegador: http://localhost:5000

### Con Docker

1. Construir la imagen:
```bash
docker build -t flask-app .
```

2. Ejecutar el contenedor:
```bash
docker run -p 5000:5000 flask-app
```

### Con Docker Compose

```bash
docker-compose up --build
```

## Pruebas

Ejecutar las pruebas unitarias:

```bash
pytest tests/ -v
```

## Personalización

Para personalizar la información mostrada, edita el archivo `templates/index.html` y reemplaza los valores entre corchetes:

- `[Nombre de la materia]`
- `[Nombre del maestro]`
- `[Nombre del alumno]`
- `[Número o nombre del grupo]`
# proyecto_final
