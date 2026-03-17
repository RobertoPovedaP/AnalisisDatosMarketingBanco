# 📊 Analítica de Campañas de Marketing en Banco Santander

## 🎯 Descripción del Proyecto
El Banco Santander ha estado desarrollando campañas de marketing directo mediante llamadas telefónicas para promover la suscripción de depósitos a plazo. Actualmente, el banco se enfrenta a ineficiencias operativas: muchas llamadas no generan conversiones, hay un alto costo operativo y se realizan demasiados contactos innecesarios sin tener claro qué perfil de cliente responde mejor.

El objetivo principal de este proyecto es reducir los costos operativos y mejorar la eficiencia identificando los perfiles con mayor probabilidad de aceptación.

## 🛠️ Herramientas Utilizadas
* **Lenguaje:** Python (Google Colab)
* **Librerías:** Pandas, NumPy, Matplotlib, Seaborn
* **Presentación Ejecutiva:** PowerPoint / PDF

## 💡 Conclusiones Clave y Perfil Ideal
A partir del análisis exploratorio y bivariado del dataset, descubrimos lo siguiente:
* **El éxito llama al éxito:** Los clientes que aceptaron una campaña en el pasado tienen un 65.1% de probabilidad de volver a aceptar.
* **El contexto económico importa:** En periodos de alta incertidumbre y tasas bajas (Euribor <2%), el depósito a plazo se convierte en una alternativa atractiva y segura para los clientes.
* **Calidad de contacto sobre cantidad:** El contacto por teléfono celular es 2.8 veces más efectivo que el fijo. Las conversiones suelen ocurrir en llamadas largas (promedio de 9.2 minutos) y la efectividad decae drásticamente después del tercer intento de contacto.
* **El Cliente Ideal:** Las tasas de conversión son notablemente más altas en personas de la tercera edad (jubilados), estudiantes y solteros, ya que suelen ser perfiles sin cargas económicas o con mayor liquidez disponible.

## 📈 Recomendaciones Estratégicas para el Banco
1. **Priorización de Llamadas:** Enfocar los esfuerzos iniciales en jubilados y estudiantes, excluyendo perfiles de menor conversión (como 'blue-collar' o 'services').
2. **Optimización del Canal y Política:** Preferir siempre el contacto a celular y establecer un límite estricto de máximo 3 llamadas por cliente para no desperdiciar recursos.
3. **Timing de Campaña:** Concentrar los esfuerzos comerciales en los meses de mayor conversión: Marzo, Septiembre, Octubre y Diciembre; y reducir la actividad en Mayo.

## 📂 Contenido del Repositorio
* `R5_Grupo_4.ipynb`: Cuaderno de Colab con el desarrollo técnico (Data Cleaning, Feature Engineering y Análisis Descriptivo).
* `presentacion_santander.pptx.pdf`: Diapositivas con el resumen ejecutivo para los tomadores de decisiones.

---
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](AQUÍ_PEGA_TU_LINK_DE_COLAB)