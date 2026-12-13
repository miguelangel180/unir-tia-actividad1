# Técnicas de Inteligencia Artificial · Actividad 1

**Laboratorio: árboles de decisión, reglas y ensemble learning** (Máster UNIR).

Clasificación supervisada multiclase sobre el dataset *Car Evaluation* (`car.csv`): se predice la aceptabilidad de un coche (`unacc`, `acc`, `good`, `vgood`) a partir de seis atributos categóricos (precio, mantenimiento, puertas, plazas, maletero y seguridad).

## Contenido

| Ruta | Descripción |
|---|---|
| `MUAVDM_TIA_Actividad1_car.ipynb` | Notebook de entrega: carga, análisis exploratorio, preprocesamiento, modelos, evaluación, comparativa, discusión y síntesis. Se guarda ya ejecutado, con todas las salidas. |
| `data/dataset_car.csv` | Dataset de la actividad (separador `;`). |
| `requirements.txt` | Librerías necesarias. |

## Modelos y resultados (conjunto de test, 346 instancias)

| Modelo | Correctas | Accuracy | TP Rate macro | FP Rate macro | F1 macro | F1 macro CV-10 |
|---|---|---|---|---|---|---|
| Árbol de decisión | 340 | 0,983 | 0,971 | 0,0052 | 0,962 | 0,955 ± 0,024 |
| Random Forest | 342 | 0,988 | 0,991 | 0,0034 | 0,976 | 0,963 ± 0,023 |

## Cómo ejecutarlo en VS Code (Windows)

Requisitos: Python 3.10 o superior, Git y VS Code con las extensiones **Python** y **Jupyter**.

```powershell
git clone https://github.com/miguelangel180/unir-tia-actividad1.git
cd unir-tia-actividad1
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
code .
```

En VS Code abre `MUAVDM_TIA_Actividad1_car.ipynb`, elige el kernel **.venv** (arriba a la derecha, *Select Kernel → Python Environments*) y pulsa **Run All**. La ejecución completa tarda alrededor de un minuto.

> Si PowerShell bloquea la activación del entorno, ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Fuente de los datos

Bohanec, M. (1988). *Car Evaluation* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5JP48
