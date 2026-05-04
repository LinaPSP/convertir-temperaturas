import streamlit as st

def convert_temperature(value, from_unit, to_unit):
    """
    Realiza la conversión lógica entre unidades de temperatura.
    """
    # Primero convertimos la entrada a Celsius
    if from_unit == "Celsius":
        celsius = value
    elif from_unit == "Fahrenheit":
        celsius = (value - 32) * 5/9
    elif from_unit == "Kelvin":
        celsius = value - 273.15
    
    # Luego convertimos de Celsius a la unidad de destino
    if to_unit == "Celsius":
        return celsius
    elif to_unit == "Fahrenheit":
        return (celsius * 9/5) + 32
    elif to_unit == "Kelvin":
        return celsius + 273.15

def main():
    # Configuración de la página
    st.set_page_config(page_title="Conversor de Temperatura", page_icon="🌡️")
    
    st.title("🌡️ Conversor de Temperatura")
    st.write("Transforma valores entre Celsius, Fahrenheit y Kelvin de forma rápida.")

    # Layout de columnas para una mejor interfaz
    col1, col2 = st.columns(2)

    with col1:
        st.subheader("Entrada")
        value = st.number_input("Introduce el valor:", value=0.0, step=0.1, format="%.2f")
        from_unit = st.selectbox("De:", ["Celsius", "Fahrenheit", "Kelvin"], key="from")

    with col2:
        st.subheader("Salida")
        to_unit = st.selectbox("A:", ["Celsius", "Fahrenheit", "Kelvin"], key="to", index=1)
        
    # Realizar conversión
    result = convert_temperature(value, from_unit, to_unit)

    # Mostrar resultado con estilo
    st.divider()
    st.metric(label=f"Resultado en {to_unit}", value=f"{result:.2f} °{to_unit}")
    
    # Información adicional (fórmulas)
    with st.expander("Ver fórmulas de conversión"):
        st.markdown(r"""
        - **Celsius a Fahrenheit:** $F = (C \cdot \frac{9}{5}) + 32$
        - **Celsius a Kelvin:** $K = C + 273.15$
        - **Fahrenheit a Celsius:** $C = (F - 32) \cdot \frac{5}{9}$
        - **Kelvin a Celsius:** $C = K - 273.15$
        """)

if __name__ == "__main__":
    main()