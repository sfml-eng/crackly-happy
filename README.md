# 🥠 Crackly Happy

Sistema web desarrollado como proyecto académico para la gestión integral de una empresa de galletas de la fortuna. La plataforma permite administrar clientes, pedidos, producción, facturación y procesos administrativos desde una única aplicación web, incorporando además un chatbot inteligente basado en Google Gemini y una pasarela de pagos.

---

## 📋 Descripción

Crackly Happy es una aplicación web desarrollada con **Flask** que centraliza la gestión de los procesos operativos y administrativos de una empresa de galletas de la fortuna.

El proyecto fue desarrollado aplicando la metodología ágil **Scrum** y siguiendo las etapas del **Ciclo de Vida del Desarrollo de Software (SDLC)**, incluyendo análisis, diseño, desarrollo, pruebas e implementación.

---

## 🚀 Funcionalidades

- Gestión de clientes.
- Gestión de pedidos.
- Gestión de producción.
- Facturación.
- Administración de usuarios.
- Catálogo de productos.
- Chatbot inteligente basado en Google Gemini.
- Pasarela de pagos.
- Generación de documentos PDF.

---

## 🤖 Chatbot Inteligente

El sistema incorpora un chatbot desarrollado con **Google Gemini**, capaz de responder consultas de los usuarios utilizando información del sistema y datos generales de la empresa.

### Capacidades

#### Información dinámica

El chatbot consulta la base de datos para responder preguntas relacionadas con:

- Productos disponibles.
- Líneas de productos.
- Precios.
- Descripciones.
- Producto más económico.
- Producto más costoso.

#### Información general

También responde preguntas frecuentes como:

- Ubicación de la empresa.
- Horarios de atención.
- Métodos de pago.
- Cobertura de envíos.
- Productos personalizados.

#### Acciones automáticas

Cuando el usuario solicita el catálogo de productos, el chatbot genera automáticamente un botón que redirige al catálogo mediante la acción:

```
[ACTION:VIEW_CATALOG]
```

---

## 🛠 Tecnologías utilizadas

- Python
- Flask
- HTML5
- CSS3
- JavaScript
- SQL
- Google Gemini API
- Flask-Mail
- ReportLab
- WeasyPrint
- PDFKit

---

## 👨‍💻 Mi participación

Durante el desarrollo del proyecto:

- Lideré la organización y coordinación del equipo.
- Participé en el análisis y diseño de la solución.
- Desarrollé funcionalidades de los módulos principales.
- Implementé la integración del chatbot basado en Google Gemini.
- Integré una pasarela de pagos.
- Realicé pruebas funcionales para validar el correcto funcionamiento del sistema.

---

## 📄 Documentación

La carpeta `docs` contiene:

- Manual Técnico
- Manual de Usuario

---

## ⚙️ Instalación

1. Clonar el repositorio.

```bash
git clone https://github.com/sfml-eng/crackly-happy.git
```

2. Instalar dependencias.

```bash
pip install -r requirements.txt
```

3. Configurar las variables de entorno correspondientes.

4. Ejecutar la aplicación.

```bash
python app.py
```

---

## 📚 Estado del proyecto

✅ Proyecto académico finalizado.

---

## 👤 Autor

**Samuel Felipe Marín Lara**

Estudiante de Ingeniería de Sistemas
