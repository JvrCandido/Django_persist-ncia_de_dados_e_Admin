# 🛰️ Alura Space — Persistência de Dados e Admin

Projeto desenvolvido durante as aulas da **Alura**, com foco em **persistência de dados no Django** e uso do **painel administrativo**.  
O site exibe uma **galeria de imagens do espaço**, com páginas dinâmicas, banco de dados integrado e estrutura organizada em apps.

---

## 📂 Estrutura do Projeto

```
Django_persistência_de_dados_e_Admin/
├── manage.py
├── requirements.txt
├── .gitignore
├── galeria/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   ├── tests.py
│   └── migrations/
│       ├── 0001_initial.py
│       ├── 0002_fotografia_categoria.py
│       ├── 0003_fotografia_publicada.py
│       ├── 0004_fotografia_data_fotografia.py
│       ├── 0005_alter_fotografia_foto.py
│       └── __init__.py
├── setup/
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   ├── __init__.py
│   └── static/
│       └── assets/
│           ├── imagens/
│           ├── logo/
│           ├── favicon/
│           └── ícones/
└── ...
```

---

## ⚙️ Instalação e Execução

### 1️⃣ Clone ou extraia o projeto

```bash
git clone https://github.com/JvrCandido/Django_persistência_de_dados_e_Admin
cd Django_persistência_de_dados_e_Admin
```

### 2️⃣ Crie e ative o ambiente virtual

```bash
python -m venv venv
source venv/bin/activate      # macOS / Linux
venv\Scripts\activate         # Windows
```

### 3️⃣ Instale as dependências

```bash
pip install -r requirements.txt
```

### 4️⃣ Execute as migrações

```bash
python manage.py migrate
```

### 5️⃣ Rode o servidor local

```bash
python manage.py runserver
```

Acesse no navegador:  
👉 **http://127.0.0.1:8000/**

---

## 🧠 Tecnologias utilizadas

- **Python 3**
- **Django**
- **HTML / CSS**
- **SQLite (banco de dados padrão)**

---

## 📸 Funcionalidades

✅ Exibição de galeria de fotos do espaço  
✅ Organização em apps Django  
✅ Upload e exibição de imagens estáticas  
✅ Administração via Django Admin  
✅ Banco de dados persistente com models personalizados  

---

## 🧑‍💻 Autor

Projeto desenvolvido com base nas aulas da **Alura**  
Adaptado e executado por **João Victor Rocha Cândido**
