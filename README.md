# Retiro Voluntario – Docker con Jupyter Lab

Proyecto listo para correr tu notebook con **Jupyter Lab en Docker** y versionarlo en **GitHub**.

## Estructura
```
retirvol-docker-jlab/
├─ Dockerfile
├─ docker-compose.yml
├─ requirements.txt
├─ Retiro Voluntario.ipynb
├─ planta032025.csv
├─ Metodología de armado.docx
├─ .gitignore
└─ README.md
```

## Requisitos
- Docker Desktop
- (Opcional) Git (para subir a GitHub)

## Ejecutar
```bash
docker compose up --build
```
Abrí: http://localhost:8888

> Seguridad: por defecto **sin token**. Para habilitar, quitá `--ServerApp.token=` o reemplazalo por `--ServerApp.token=TUSEGURIDAD` en `Dockerfile`/`docker-compose.yml`.

## Subir a GitHub
```bash
git init
git add .
git commit -m "Inicial: entorno Docker + Jupyter Lab"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/Retiro-Voluntario.git
git push -u origin main
```

## Dependencias
Editá `requirements.txt` si agregás librerías y reconstruí:
```bash
docker compose build
```
