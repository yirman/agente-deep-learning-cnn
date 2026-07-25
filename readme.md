# 🧠 Agente con Deep Learning: Identificación de Facetas Emocionales

**Universidad Nacional Experimental de Guayana (UNEG)**
*   **Departamento:** Ciencia y Tecnología 🔬
*   **Proyecto de Carrera:** Ingeniería en Informática 💻
*   **Asignatura:** Inteligencia Artificial 🧠
*   **Profesor:** Manuel Paniccia 👨‍🏫
*   **Desarrolladores:** Antoniel Noriega 👨‍💻 y Germán Guevara. 👨‍💻

---

## 📌 Descripción del Proyecto

Este proyecto consiste en el desarrollo de un algoritmo basado en Redes Neuronales Convolucionales (CNN) utilizando la API de alto nivel Keras. El sistema está diseñado para ejecutarse en el entorno de Google Colab. El objetivo principal del agente es aprender a reconocer los rostros de los dos desarrolladores del proyecto y clasificarlos en cinco facetas emocionales:
*   Alegre (o sonriendo)😁
*   Triste😢
*   Con ira😡
*   Sorprendido😲
*   Neutral😐

---

## 📂 Fase 1: Preparación del Dataset en Google Drive

Para ejecutar este código, el entorno de Google Colab necesita acceder a las imágenes de entrenamiento.

1.  Asegúrese de que el archivo con las imágenes comprimidas se llame `dataset.zip`.
2.  Las imágenes extraídas se organizarán en 10 clases específicas (ej. `estudiante1_alegre`, `estudiante2_ira`, etc.).
3.  Suba el archivo `dataset.zip` directamente a la ruta principal de su Google Drive para que coincida con la ruta genérica configurada en el código (`/content/drive/My Drive/dataset.zip`).

---

## 🚀 Fase 2: Instalación y Ejecución en Google Colab

Siga estos pasos para iniciar el entrenamiento de la red neuronal:

1.  Abra el archivo `.ipynb` suministrado en Google Colab.
2.  Configure el entorno de ejecución asegurándose de utilizar aceleración por hardware (GPU T4).
3.  Ejecute la primera celda del cuaderno. Esto conectará Google Colab con su Google Drive, extraerá las imágenes en el directorio `/content/dataset` y realizará una limpieza de archivos basura del sistema operativo (como `__MACOSX` y `._*`).
4.  El código cargará las imágenes de entrenamiento y validación redimensionándolas a 150x150 píxeles, utilizando lotes (*batches*) de 32.
5.  El entrenamiento de la red convolucional (que incluye capas `Conv2D`, `MaxPooling2D` y técnicas de aumento de datos) se realizará durante 15 épocas.
6.  Al finalizar, el modelo entrenado se guardará automáticamente como `agente_emociones.keras`.
7.  El script generará de forma automática un reporte de clasificación detallado y una Matriz de Confusión para evaluar el rendimiento.

---

## 🧪 Fase 3: Uso del Motor de Inferencia (Pruebas)

Una vez completado el entrenamiento, puede probar el agente con fotografías nuevas utilizando la función integrada `clasificar_rostro`.

1.  Suba una imagen nueva al entorno temporal de Colab (por ejemplo, `/content/sorprendido.jpg` o `/content/ira.jpg`).
2.  Ejecute la función pasándole la ruta de la imagen:
    ```python
    clasificar_rostro('/content/tu_foto.jpg')
    ```
3.  El sistema imprimirá el veredicto del agente, indicando a qué estudiante y emoción pertenece, junto con el porcentaje de confianza matemática de la predicción.