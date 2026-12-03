<p align="center">
  <img src=".github/header.svg" alt="Conversor de temperatura: Celsius, Fahrenheit y Kelvin"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Streamlit-app-4a4743?style=flat-square&labelColor=1d1c1a&logo=streamlit&logoColor=fbf9f4" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Python-3-4a4743?style=flat-square&labelColor=1d1c1a&logo=python&logoColor=fbf9f4" alt="Python"/>
</p>

# Conversor de temperatura

Aplicación en Streamlit que convierte valores entre Celsius, Fahrenheit y Kelvin.

## Qué hace

- Convierte en cualquier dirección entre las tres escalas.
- Muestra el resultado al instante, con dos decimales.
- Trae las fórmulas de conversión en un desplegable.

## Fórmulas

| De → a | Fórmula |
|---|---|
| Celsius → Fahrenheit | F = C · 9/5 + 32 |
| Celsius → Kelvin | K = C + 273,15 |
| Fahrenheit → Celsius | C = (F − 32) · 5/9 |
| Kelvin → Celsius | C = K − 273,15 |

## Cómo correrla

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Licencia

Código bajo [MIT](LICENSE).

---

<sub>Un trabajo de <b>Lina Paola Solórzano Prieto</b>, arquitecta · <a href="https://atmosferas.xyz">atmosferas.xyz</a> · <a href="https://github.com/LinaPSP">más trabajos</a></sub>
