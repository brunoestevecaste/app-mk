# Content Generator (Streamlit + Groq)

App de Streamlit para generar contenido SEO por plataforma, tono y audiencia usando un modelo de Groq.

## Requisitos

- Python 3.10+ (recomendado)
- API key de Groq

## Instalacion local

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Configurar API key

Opciones:

1. Pegarla en la caja de texto `Groq API Key` dentro de la app.
2. Usar `.env` (crea el archivo a partir de `.env.example`):

```bash
cp .env.example .env
# luego edita .env y pon tu key real
```

## Ejecutar la app

```bash
streamlit run app01.py
```

## Subir a GitHub

```bash
git init
git add .
git commit -m "Initial commit: Streamlit app + setup files"
git branch -M main
git remote add origin <URL_DEL_REPO>
git push -u origin main
```

## Notas

- `.env` esta ignorado por `.gitignore` para no subir claves privadas.
- Se incluye `.env.example` como plantilla segura.
