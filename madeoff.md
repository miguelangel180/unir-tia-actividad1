# Resumen del trabajo realizado: Actividad 1 de Técnicas de IA

**Máster UNIR · Técnicas de Inteligencia Artificial · Actividad 1. Laboratorio: árboles de decisión, reglas y ensemble learning**
Fecha: 13/12/2026 · Repositorio: https://github.com/miguelangel180/unir-tia-actividad1

## 1. Objetivo de la actividad

Resolver un problema de **clasificación supervisada** con Python sobre el dataset `car.csv`: analizar los datos, entrenar al menos dos modelos (árboles de decisión, random forest, reglas o ensemble), evaluarlos y compararlos, discutir los resultados y elaborar una síntesis del proceso.

**Entregables:**
1. Un notebook de Python.
2. Un PDF con la declaración de uso de la IA (máximo 2 páginas, Arial 12, interlineado 1,5).

## 2. Punto de partida y configuración

- Materiales de la asignatura: enunciado (`vidama03_act1.docx`), notebook base (`MUAVDM_TIA_Actividad 1_NotebookBase.ipynb`), dataset (`dataset_car.csv`) y plantilla de la declaración de IA.
- Entorno local: Windows con VS Code y las extensiones Python y Jupyter.
- Repositorio en GitHub creado por el alumno; el trabajo se ha entregado mediante *pull requests* revisados e integrados por él.

## 3. Cronología

| Paso | Qué se hizo | Resultado |
|---|---|---|
| [PR 1](https://github.com/miguelangel180/unir-tia-actividad1/pull/1) | Estructura del repositorio (`data/`, `requirements.txt`, `README.md`, `.gitignore`) y notebook completo siguiendo el notebook base: carga, EDA, preprocesamiento, árbol de decisión, Random Forest, evaluación, comparativa, discusión y síntesis. | Integrado |
| [PR 2](https://github.com/miguelangel180/unir-tia-actividad1/pull/2) | Verificación de las referencias (cita oficial del dataset con DOI, DOI de Breiman, autores de scikit-learn). Trazabilidad (versiones, semilla, SHA-256 del CSV), controles automáticos (`assert`) y nueva sección de **validación crítica**. Exportación de resultados a `resultados/`. | Integrado |
| [PR 3](https://github.com/miguelangel180/unir-tia-actividad1/pull/3) | La URL de respaldo del dataset apunta a este repositorio en lugar del de la asignatura. El CSV del alumno es idéntico al de `data/`. | Integrado |
| Declaración de IA | Redactada sobre la plantilla de UNIR con los 3 apartados pedidos; 2 páginas en Arial 12 con interlineado 1,5. Se entrega en Word y en PDF. | Entregada en el proyecto |

## 4. Decisiones técnicas

- **Duplicados:** se eliminan 23 filas duplicadas (de 1750 quedan 1727) para evitar fuga de datos entre entrenamiento y test.
- **Codificación ordinal** respetando el orden natural de cada atributo; se comprobó que supera a One-Hot.
- **Evaluación:** partición 80/20 estratificada y `GridSearchCV` con validación cruzada estratificada de 5 particiones, optimizando la **F1 macro** porque las clases están desbalanceadas (69 % `unacc`).
- **Modelos:** árbol de decisión (interpretable, equivale a reglas SI-ENTONCES) y Random Forest (*ensemble* de tipo *bagging*).

## 5. Resultados clave

| Métrica | Árbol de decisión | Random Forest |
|---|---|---|
| Correctas en test (de 346) | 340 (98,3 %) | 342 (98,8 %) |
| F1 macro en test | 0,962 | 0,976 |
| TP Rate macro / FP Rate macro | 0,971 / 0,0052 | 0,991 / 0,0034 |
| F1 macro con CV repetida 5x5 | 0,945 ± 0,028 | 0,951 ± 0,031 |
| Sobreajuste (F1 entrenamiento − test) | 0,038 | 0,007 |

**Conclusiones de la validación crítica:**
- Ambos modelos superan con creces a un clasificador trivial, que solo alcanza una F1 macro de 0,21.
- El rendimiento realista es una F1 macro de alrededor de 0,95.
- La ventaja del Random Forest **no es estadísticamente significativa**: p = 0,59 en la prueba t corregida de Nadeau-Bengio y p = 0,50 en McNemar.
- Todos los errores se producen entre clases contiguas.
- Recomendación: el Random Forest si se prioriza la capacidad predictiva, y el árbol si se necesita interpretabilidad.

## 6. Cómo ejecutarlo

```powershell
git pull                      # o git clone https://github.com/miguelangel180/unir-tia-actividad1.git
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
code .
```

Abrir `MUAVDM_TIA_Actividad1_car.ipynb`, seleccionar el kernel `.venv` y pulsar **Run All** (entre 1 y 2 minutos). Deben obtenerse las mismas cifras.

## 7. Pendientes antes de entregar

- [ ] Poner los apellidos en la celda «Presentado por» del notebook y en la declaración de IA.
- [ ] Pegar en la declaración el enlace compartido de la conversación con Claude.
- [ ] Revisar la declaración para que refleje la experiencia propia y exportarla de nuevo a PDF desde Word.
- [ ] Ejecutar el notebook en el PC propio con **Run All** y guardarlo con las salidas antes de subirlo.
- [ ] (Opcional) En GitHub, comprobar que el repositorio tiene la visibilidad deseada para la entrega.
