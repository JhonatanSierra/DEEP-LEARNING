# 🧠 Deep Learning con DermaMNIST

Proyecto de clasificación de imágenes dermatológicas utilizando técnicas avanzadas de Deep Learning, optimización de hiperparámetros y transfer learning.

## 📋 Descripción del Proyecto

Este repositorio contiene dos notebooks complementarios que implementan diferentes enfoques para la clasificación de imágenes médicas del dataset *DermaMNIST*:

1. **DermaMNIST_Optimizado.ipynb** - Optimización desde cero con TensorFlow/Keras
2. **CON_PRE.ipynb** - Transfer Learning con PyTorch y ResNet18 preentrenado

---

## 📊 Dataset: DermaMNIST

- *Tipo:* Imágenes dermatológicas
- *Dimensiones:* 28x28x3 (RGB)
- *Clases:* 7 tipos de lesiones cutáneas
- *Muestras totales:* ~10,000 imágenes
- *Fuente:* [MedMNIST](https://medmnist.com/)

### Clases del Dataset:
- Actinic keratoses (queratosis actínica)
- Basal cell carcinoma (carcinoma basocelular)
- Benign keratosis-like lesions (lesiones benignas tipo queratosis)
- Dermatofibroma
- Melanoma
- Melanocytic nevi (nevos melanocíticos)
- Vascular lesions (lesiones vasculares)

---

## 📓 Notebooks

### 1️⃣ DermaMNIST_Optimizado.ipynb

*Enfoque:* Construcción y optimización progresiva de redes neuronales desde cero

#### 🎯 Objetivos:
- Comprender problemas de *underfitting* y *overfitting*
- Aplicar técnicas de *regularización* efectivas
- Optimización automática de hiperparámetros con *Keras Tuner*
- Evaluación exhaustiva con métricas completas

#### 🔬 Modelos Implementados:

| Modelo | Descripción | Objetivo |
|--------|-------------|----------|
| 🔴 *Baseline* | Red neuronal simple (8 neuronas) | Demostrar underfitting |
| 🟡 *Overfitting* | Red profunda con datos limitados | Mostrar overfitting |
| 🟢 *Regularizado* | Dropout + Batch Norm + L2 | Aplicar regularización |
| 🔵 *Optimizado* | Keras Tuner (búsqueda automática) | Hiperparámetros óptimos |

#### 📦 Técnicas Aplicadas:
- *Regularización L2* - Penalización de pesos
- *Dropout* (0.1-0.5) - Prevención de co-adaptación
- *Batch Normalization* - Estabilización del entrenamiento
- *Early Stopping* - Detención temprana con patience=8
- *Learning Rate Reduction* - Ajuste dinámico del learning rate
- *Data Augmentation* - Aumento de datos de entrenamiento

#### 📈 Resultados:
- Comparación automática de 4 modelos
- Análisis visual con gráficos comparativos
- Matriz de confusión y métricas detalladas
- Reporte de clasificación completo

---

### 2️⃣ CON_PRE.ipynb

*Enfoque:* Transfer Learning con modelo preentrenado en ImageNet

#### 🎯 Objetivos:
- Aprovechar *conocimiento preentrenado* de ImageNet
- Implementar arquitectura *SE-ResNet18* (Squeeze-and-Excitation)
- Aplicar *data augmentation* avanzado
- Fine-tuning de modelo preentrenado

#### 🏗 Arquitectura:


ResNet18 Pretrained (ImageNet)
    ↓
+ SE-Blocks (Squeeze-and-Excitation)
    ↓
Custom Classifier (7 clases)


#### 🔧 Componentes Técnicos:

*SE-Block (Squeeze-and-Excitation):*
- Mecanismo de atención en canales
- Mejora representaciones con recalibración adaptativa
- Reducción de parámetros con ratio=16

*Data Augmentation:*
- Resize(224, 224) - Ajuste para ResNet
- RandomHorizontalFlip() - Flip horizontal aleatorio
- RandomRotation(15) - Rotación ±15°
- ColorJitter() - Variación de brillo/contraste
- Normalize(mean=[0.5], std=[0.5]) - Normalización

#### ⚙ Hiperparámetros Configurables:
python
epochs = 25          # Número de épocas
lr = 1e-3           # Learning rate
weight_decay = 1e-4 # Regularización L2
batch_size = 64     # Tamaño del batch


#### 📊 Evaluación:
- *Classification Report* completo por clase
- *Confusion Matrix* visualizada con heatmap
- *Visualización de predicciones* individuales con confianza
- Métricas: Precision, Recall, F1-Score

---

## 🚀 Instalación y Uso

### Requisitos Previos:
- Python 3.8+
- Jupyter Notebook o VS Code con extensión de Jupyter
- GPU recomendada (opcional pero acelera el entrenamiento)

### 1. Clonar el Repositorio:
bash
git clone <repository-url>
cd DEEP-LEARNING-main


### 2. Instalar Dependencias:

*Para DermaMNIST_Optimizado.ipynb (TensorFlow):*
bash
pip install medmnist keras-tuner scikit-learn seaborn tensorflow


*Para CON_PRE.ipynb (PyTorch):*
bash
pip install medmnist torch torchvision timm


### 3. Ejecutar Notebooks:

*Opción A - Jupyter Notebook:*
bash
jupyter notebook


*Opción B - VS Code:*
1. Abrir VS Code
2. Instalar extensión "Jupyter"
3. Abrir el archivo .ipynb
4. Seleccionar kernel de Python
5. Ejecutar celdas secuencialmente

---

## 📊 Resultados Esperados

### DermaMNIST_Optimizado.ipynb:
- *Baseline:* ~45-55% accuracy (underfitting)
- *Overfitting:* ~70-80% train, ~50-60% test (overfitting evidente)
- *Regularizado:* ~60-70% test (mejor generalización)
- *Optimizado:* ~70-75% test (hiperparámetros óptimos)

### CON_PRE.ipynb:
- *SE-ResNet18:* ~75-85% test accuracy
- Mejor aprovechamiento de features preentrenadas
- Convergencia más rápida (transfer learning)

---

## 📁 Estructura del Proyecto


DEEP-LEARNING-main/
│
├── DermaMNIST_Optimizado.ipynb    # Optimización desde cero (Keras)
├── CON_PRE.ipynb                  # Transfer Learning (PyTorch)
├── README.md                      # Este archivo
│
└── tuner_results/                 # Resultados de Keras Tuner (generado)
    └── dermamnist_optimization/


---

## 🔍 Comparación de Enfoques

| Aspecto | DermaMNIST_Optimizado | CON_PRE |
|---------|----------------------|---------|
| *Framework* | TensorFlow/Keras | PyTorch |
| *Estrategia* | Entrenamiento desde cero | Transfer Learning |
| *Arquitectura* | Sequential (Dense layers) | ResNet18 + SE-Blocks |
| *Optimización* | Keras Tuner automático | Manual con comentarios |
| *Velocidad* | Más lento (búsqueda) | Más rápido (pretrained) |
| *Accuracy* | ~70-75% | ~75-85% |
| *Mejor para* | Aprendizaje conceptual | Resultados de producción |

---

## 🧪 Experimentos Sugeridos

### Para DermaMNIST_Optimizado.ipynb:
1. Aumentar max_trials en Keras Tuner (actualmente 15)
2. Probar diferentes arquitecturas base
3. Implementar class weights para balanceo de clases
4. Experimentar con diferentes optimizadores (Adam, SGD, RMSprop)

### Para CON_PRE.ipynb:
1. Variar tamaño de imagen: Resize((112, 112)) o (299, 299)
2. Ajustar hiperparámetros: lr, weight_decay, epochs
3. Probar otros modelos: ResNet34, EfficientNet, ViT
4. Implementar class weights en CrossEntropyLoss
5. Agregar más data augmentation

---

## 📚 Conceptos de Deep Learning Cubiertos

### Problemas Fundamentales:
- ❌ *Underfitting* - Modelo muy simple, no aprende patrones
- ❌ *Overfitting* - Modelo memoriza datos de entrenamiento

### Soluciones Implementadas:
- ✅ *Regularización L2* - Penaliza pesos grandes
- ✅ *Dropout* - Desactiva neuronas aleatoriamente
- ✅ *Batch Normalization* - Normaliza activaciones
- ✅ *Early Stopping* - Detiene entrenamiento óptimo
- ✅ *Data Augmentation* - Aumenta variabilidad de datos
- ✅ *Transfer Learning* - Reutiliza conocimiento preentrenado
- ✅ *Attention Mechanisms* - SE-Blocks para atención en canales

### Técnicas Avanzadas:
- 🔹 *Keras Tuner* - Optimización automática de hiperparámetros
- 🔹 *Learning Rate Scheduling* - Ajuste dinámico del learning rate
- 🔹 *Squeeze-and-Excitation* - Recalibración adaptativa de features
- 🔹 *Fine-tuning* - Ajuste de modelo preentrenado

---

## 📖 Referencias y Recursos

### Datasets:
- [MedMNIST](https://medmnist.com/) - Colección de datasets médicos
- [DermaMNIST Paper](https://arxiv.org/abs/2010.14925)

### Arquitecturas:
- [ResNet Paper](https://arxiv.org/abs/1512.03385) - Deep Residual Learning
- [SE-Net Paper](https://arxiv.org/abs/1709.01507) - Squeeze-and-Excitation Networks

### Frameworks:
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [PyTorch Documentation](https://pytorch.org/)
- [Keras Tuner Guide](https://keras.io/keras_tuner/)

---

## 🤝 Contribuciones

Este proyecto es educativo y está abierto a mejoras. Puedes contribuir:

1. Añadiendo nuevos modelos o arquitecturas
2. Mejorando visualizaciones
3. Optimizando hiperparámetros
4. Documentando experimentos adicionales
5. Reportando issues o bugs

---

## 📝 Notas Importantes

### ⚠ Consideraciones Médicas:
- Este proyecto es *solo con fines educativos*
- *NO usar* para diagnósticos médicos reales
- Los modelos requieren validación clínica profesional
- Dataset simplificado (28x28) vs. imágenes médicas reales de alta resolución

### 💻 Recursos Computacionales:
- *CPU:* Funcional pero lento (~30-60 min por modelo)
- *GPU:* Recomendado (~5-15 min por modelo)
- *RAM:* Mínimo 8GB, recomendado 16GB
- *Disco:* ~2GB para datasets y modelos

### 🔄 Reproducibilidad:
- Seeds fijadas: np.random.seed(42), tf.random.set_seed(42), torch.manual_seed(42)
- Resultados pueden variar ligeramente por hardware/versión de librerías
- Keras Tuner usa búsqueda aleatoria (resultados no deterministas)

---

## 📧 Contacto y Soporte

Para preguntas, problemas o sugerencias sobre este proyecto:

- 📫 Abrir un *Issue* en el repositorio
- 💬 Discusiones en la sección de *Discussions*
- 📚 Consultar documentación oficial de frameworks

---

## 🎓 Aprendizaje y Educación

Este proyecto está diseñado para:

- ✅ *Estudiantes* aprendiendo Deep Learning
- ✅ *Desarrolladores* explorando clasificación de imágenes médicas
- ✅ *Investigadores* experimentando con técnicas de regularización
- ✅ *Profesionales* comparando TensorFlow vs PyTorch

### Orden de Aprendizaje Sugerido:
1. Ejecutar DermaMNIST_Optimizado.ipynb completamente
2. Analizar resultados y gráficos comparativos
3. Ejecutar CON_PRE.ipynb para ver transfer learning
4. Comparar ambos enfoques
5. Experimentar con modificaciones sugeridas

---

## 📜 Licencia

Este proyecto es de código abierto y está disponible para uso educativo.

---

## 🌟 Agradecimientos

- *MedMNIST Team* - Por proporcionar datasets médicos accesibles
- *TensorFlow/Keras Team* - Por el framework intuitivo
- *PyTorch Team* - Por el framework flexible
- *Comunidad de Deep Learning* - Por recursos y documentación

---

## 📊 Changelog

### Versión Actual:
- ✅ Implementación de 4 modelos progresivos (Keras)
- ✅ Transfer Learning con SE-ResNet18 (PyTorch)
- ✅ Optimización automática con Keras Tuner
- ✅ Visualizaciones completas y métricas detalladas
- ✅ Documentación exhaustiva

### Mejoras Futuras:
- 🔜 Ensemble de modelos
- 🔜 Interpretabilidad con Grad-CAM
- 🔜 Deployment con FastAPI
- 🔜 Interfaz web con Streamlit

---

*⭐ Si este proyecto te fue útil, considera darle una estrella al repositorio!*

*🚀 Happy Deep Learning!*
