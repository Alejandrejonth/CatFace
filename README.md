🐱 CatFace Security Bot: Vigilancia con IA y Telegram
Proyecto de Visión Artificial - Desarrollo de Interfaces

Este sistema es una solución de seguridad inteligente que utiliza Haar Cascades para detectar rostros de gatos a través de una cámara en tiempo real. Al identificar un objetivo, el sistema no solo alerta localmente, sino que notifica de forma masiva a todos los usuarios registrados mediante Telegram.

![CATFACE](https://github.com/user-attachments/assets/65a33ae8-8fd4-4178-9bca-1ea3810c9593)

🚀 Funcionalidades Principales
Detección con Clasificadores en Cascada: Implementa el algoritmo de Viola-Jones para reconocer patrones faciales felinos.

Notificación Push Masiva: Al detectar un objetivo, el sistema recorre la base de datos MySQL y envía un mensaje ("Gato encontrado") y la foto de la captura a cada usuario registrado.

Procesamiento OpenCV: Conversión a escala de grises, ecualización de histograma y marcado de objetivos mediante elipses.

Gestión de Usuarios vía Bot: Registro dinámico de nuevos usuarios mediante el comando nombre:TuNombre.

Captura On-Demand: Permite a los usuarios solicitar una foto en vivo enviando la palabra foto al bot.

🛠️ Especificaciones Técnicas
Framework: Qt 5.x (C++).

Librerías: OpenCV 4.x, QtNetwork, QtSql.

Base de Datos: MySQL (Gestión de ChatIDs y logs con Unix Timestamps).

Hardware: Cámara web estándar y conexión a internet.

🇺🇸 English Version (README.md)
🐱 CatFace Security Bot: AI Vision & Telegram Security
Computer Vision Project - Interface Development

An intelligent security solution that leverages Haar Cascades to detect cat faces in real-time via webcam. Once a target is identified, the system triggers a mass notification to all registered users through a Telegram Bot, sending both a text alert and the captured image.

🚀 Key Features
Cascade Classifier Detection: Implements the Viola-Jones algorithm to recognize feline facial patterns.

Mass Push Notifications: Upon detection, the system queries the MySQL database and broadcasts the alert and photo to every registered ChatID.

Advanced OpenCV Processing: Includes grayscale conversion, histogram equalization for better contrast, and target highlighting using ellipses.

Bot-Based User Management: Dynamic registration for new users via the nombre:YourName command.

On-Demand Capture: Users can request a live snapshot at any time by sending the word foto to the bot.

🛠️ Technical Specifications
Framework: Qt 5.x (C++).

Libraries: OpenCV 4.x, QtNetwork, QtSql.

Database: MySQL (Management of ChatIDs and logs using Unix Timestamps).

Hardware: Standard webcam and active internet connection.
**Developed by:** Jonathan alejandre 
**Academic Institution:** University of Guadalajara
**Year:** 2021
