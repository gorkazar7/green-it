# Sistema de Auditoría de Sostenibilidad (Green IT)

Este repositorio ejecuta automáticamente una medición de consumo
energético y huella de carbono cada vez que subes código (**git push**),
sin necesidad de servidores complejos externos.


## 📂 Estructura del Proyecto

    MI-PROYECTO/
    │
    ├── .github/workflows/
    │   └── eco-pipeline.yml     <-- Automatización (GitHub Actions)
    │
    ├── main.py                  <-- Tu aplicación (Código limpio)
    └── README.md

**Nota:** Este sistema asume que tienes un repositorio separado
(`eco-utils`) con el script `emissions_runner.py`.\
Si prefieres tenerlo todo junto, simplemente pon `emissions_runner.py`
al lado de `main.py` y actualiza la ruta en el pipeline.

## 🚀 Cómo funciona

1.  Editas tu código (`main.py`).
2.  Haces **git push**.
3.  Vas a la pestaña **Actions** en GitHub.
4.  Entras en la ejecución actual y verás una tabla resumen con el CO₂
    generado por tu script.

## 📊 Interpretación de Datos

**CodeCarbon** mide el consumo real de la CPU durante la ejecución de tu
script en los servidores de GitHub (Azure/Linux).

-   **Emisiones (kg):** Cantidad de CO₂ liberado por la electricidad
    consumida por tu script.\
-   **Energía (kWh):** Electricidad consumida por el procesador.