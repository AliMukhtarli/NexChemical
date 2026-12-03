# NexChemical

NexChemical is a Django project for a chemical product catalogue. The public site has a home page, an about page, a filterable product list, a product detail page, and a contact page. A read-only REST API exposes products, categories, and subcategories. Contact messages can also be created through the API.

The default copy in the templates uses the name Principal Chemistry. Pages are server-rendered HTML. This repository does not include a separate frontend build.

## Features

- Categories, subcategories, and products with SKU, price, unit, formulation, stock, and images
- Optional purity, certification note, registration number, dosage text, and a safety data sheet file
- Chemical composition rows on a product
- Search and category filters on the catalogue
- Contact form that stores a message
- Company info and regional offices, edited in the Django admin
- Django REST Framework endpoints for the catalogue and contact data
- SQLite in local development

## Technologies

- Python
- Django 6.1
- Django REST Framework
- django-cors-headers
- Pillow
- python-decouple

## Requirements

- Python 3.12 or newer
- pip

## Installation

```bash
git clone https://github.com/AliMukhtarli/NexChemical.git
cd NexChemical
python -m venv .venv
```

Windows:

```bat
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

macOS and Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

`manage.py` uses `config.settings.dev`. The development database is `db.sqlite3`. `SECRET_KEY` can be set in a `.env` file. If it is missing, development falls back to a local placeholder that must not be used in production.

## Usage

| Path | Purpose |
| --- | --- |
| `/` | Home, with up to six active products |
| `/about/` | About page |
| `/catalogue/` | Product list. Query params: `category`, `subcategory`, `q` |
| `/catalogue/<slug>/` | Product detail |
| `/contact/` | Contact form, company info, regional offices |
| `/admin/` | Django admin |
| `/api/catalogue/products/` | Read-only products. Lookup by slug. Filters: `category`, `subcategory`, `q` |
| `/api/catalogue/categories/` | Categories |
| `/api/catalogue/subcategories/` | Subcategories |
| `/api/contact/messages/` | Create a contact message |
| `/api/contact/company-info/` | Company info |
| `/api/contact/offices/` | Regional offices |

Add catalogue data from the admin after creating a superuser. Until then, the home page reports that there are no products.

## Project structure

```text
apps/
├── core/         Home and about pages
├── catalogue/    Products, templates, and catalogue API
└── contact/      Contact form, company info, contact API
config/
├── settings/     base, dev, and prod settings
└── urls.py
templates/core/   Base layout
manage.py
requirements.txt
```

## Future improvements

- Expand the server-rendered pages beyond the current minimal markup
- Add product seed data so the catalogue is not empty on a fresh database
