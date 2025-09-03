# The-Overview
Calculadora financiera
import streamlit as st
import pandas as pd
import plotly.express as px

st.set_page_config(page_title="Calculadora Financiera", layout="wide")

st.title("Calculadora Financiera Interactiva - MVP")

# -------------------------------
# DATOS PRE-CARGADOS
# -------------------------------
data = [
    # Mes, Lønn, Studielån, AHORRO, Gastos dict
    {
        "Mes":"Enero 25",
        "Lønn":16305,
        "Studielån":50756,
        "Ahorro":27845,
        "Gastos":{
            "Husleie":5000,
            "Kredittkort":20000,
            "iD3":1650,
            "VW service":312,
            "Mat":3000,
            "Hudpleieprodukter":1200,
            "Trening/svømming":220,
            "Ekstra":2000,
            "HPV vaccine Rovilyn":1618,
            "Reise/Bilforsikring":1000,
            "Mobilabonnement":500,
            "Lading/Parkering":700,
            "Strøm":800,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":421,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Febrero 25",
        "Lønn":18300,
        "Studielån":19000,
        "Ahorro":6998,
        "Gastos":{
            "Husleie":5000,
            "Kredittkort":10000,
            "iD3":1650,
            "VW service":312,
            "Mat":3000,
            "Sussi":2200,
            "Trening/svømming":220,
            "Ekstra":2000,
            "Klarna":804,
            "Bompenger":500,
            "Reise/Bilforsikring":1400,
            "Mobilabonnement":500,
            "Lading/Parkering":700,
            "Strøm":800,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":421,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Marzo 25",
        "Lønn":14100,
        "Studielån":19000,
        "Ahorro":7425,
        "Gastos":{
            "Husleie":5000,
            "Kredittkort":7000,
            "iD3":1650,
            "VW service":312,
            "Mat":3000,
            "Zalando":1095,
            "Trening/svømming":220,
            "Ekstra":2000,
            "Klarna":666,
            "Kirkens Nødhjelp":300,
            "Reise/Bilforsikring":1187,
            "Mobilabonnement":500,
            "Lading/Parkering":700,
            "Strøm":800,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":450,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Abril 25",
        "Lønn":12900,
        "Studielån":19000,
        "Ahorro":6986,
        "Gastos":{
            "Husleie":5000,
            "Kredittkort":6500,
            "iD3":1650,
            "VW service":312,
            "Mat":3000,
            "Trening/svømming":220,
            "Alejandro Klær":1500,
            "Ekstra":2000,
            "Kirkens Nødhjelp":300,
            "Reise/Bilforsikring":1187,
            "Mobilabonnement":500,
            "Lading/Parkering":700,
            "Strøm":800,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":450,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Mayo 25",
        "Lønn":13650,
        "Studielån":19000,
        "Ahorro":8983,
        "Gastos":{
            "Husleie":5000,
            "Kredittkort":5000,
            "iD3":1650,
            "VW service":312,
            "Mat":3000,
            "Trening/svømming":220,
            "Ekstra":2000,
            "Alejandro Klær":1500,
            "Kirkens Nødhjelp":300,
            "Reise/Bilforsikring":1187,
            "Mobilabonnement":500,
            "Lading/Parkering":453,
            "Bompenger":500,
            "Strøm":800,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":450,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Junio 25",
        "Lønn":54621,
        "Studielån":13790,
        "Ahorro":39968,
        "Gastos":{
            "Restskatt":7000,
            "Husleie":5000,
            "Kredittkort":18000,
            "iD3":1650,
            "VW service":312,
            "Mat/Strøm":4000,
            "Ekstra":2000,
            "Reise/Bilforsikring":1187,
            "Mobilabonnement":500,
            "Klarna":596,
            "Lading/Parkering":453,
            "Bompenger":500,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":450,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Julio 25",
        "Lønn":28400,
        "Studielån":0,
        "Ahorro":2519,
        "Gastos":{
            "Husleie":5000,
            "Kredittkort":8000,
            "iD3":1650,
            "VW service":312,
            "Mat":2000,
            "Ekstra":2000,
            "Klarna":2634,
            "Reise/Bilforsikring":1187,
            "Mobilabonnement":500,
            "Lading/Parkering":453,
            "Bompenger":500,
            "Strøm":400,
            "Brilleland abonnement":320,
            "Politibot":350,
            "Strømmetjenester":450,
            "Naturvernforbundet":125
        }
    },
    {
        "Mes":"Agosto 25",
        "Lønn":18966,
        "Studielån":54330,
        "Ahorro":28486,
        "Gastos":{
            "Husleie":5500,
            "Kredittkort":25000,
            "iD3":1650,
            "VW service":312,
            "Mat":3500,
            "Ekstra":2000,
            "Bøker":950,
            "Reise/Bilforsikring":1187,
            "Mobilabonnement":500,
            "Ny telefon":384,
            "Semesteregistering":875,
            "Kontaktlinser":604,
            "Lading/Parkering":453,
            "Bompenger":500,
            "Strøm":500,
            "Brilleland abonnement":320,
            "Strømmetjenester":450,
            "Naturvernforbundet":125
        }
    }
]

# -------------------------------
# CONVERTIR DATOS A DATAFRAME PARA GRAFICOS
# -------------------------------
df_list = []
for mes in data:
    for gasto, valor in mes["Gastos"].items():
        df_list.append({
            "Mes": mes["Mes"],
            "Categoria": gasto,
            "Monto": valor
        })
df_gastos = pd.DataFrame(df_list)

# Sumar Lønn y Studielån como "Ingresos"
df_ingresos = pd.DataFrame([{
    "Mes": mes["Mes"],
    "Categoria": "Lønn", 
    "Monto": mes["Lønn"]
} for mes in data])
df_ingresos2 = pd.DataFrame([{
    "Mes": mes["Mes"],
    "Categoria": "Studielån", 
    "Monto": mes["Studielån"]
} for mes in data])
df_ingresos = pd.concat([df_ingresos, df_ingresos2])

# -------------------------------
# COLOR POR MARCA/CATEGORIA
# -------------------------------
color_map = {
    "VW service":"#A8A8A8",
    "iD3":"#A8A8A8",
    "Klarna":"#FFA8CD",
    "Zalando":"#FF6900",
    "Naturvernforbundet":"#0C775D",
    "Brilleland abonnement":"#F18A00",
    "Lønn":"#005AA4",
    "Studielån":"#4CAF50"
}

# Colores genéricos para otras categorías
otras = [c for c in df_gastos["Categoria"].unique() if c not in color_map]
import random
import matplotlib.colors as mcolors
available_colors = list(mcolors.CSS4_COLORS.keys())
for i, cat in enumerate(otras):
    color_map[cat] = available_colors[i*5 % len(available_colors)]

# -------------------------------
# SLIDER PARA SIMULAR AHORRO EXTRA
# -------------------------------
st.sidebar.header("Simulación de ahorro extra")
ahorro_extra = st.sidebar.slider("Ahorro extra mensual NOK", 0, 10000, 0, 500)

# -------------------------------
# GRÁFICO DE GASTOS POR MES
# -------------------------------
df_plot = df_gastos.copy()
df_plot["Monto"] = df_plot["Monto"] + ahorro_extra/len(data)  # simula que todo ahorro extra se aplica a gastos (aprox)

fig = px.bar(
    df_plot,
    x="Mes",
    y="Monto",
    color="Categoria",
    color_discrete_map=color_map,
    title="Gastos por mes",
    text="Monto"
)
fig.update_layout(barmode='stack', xaxis={'categoryorder':'array', 'categoryarray':[mes["Mes"] for mes in data]})
st.plotly_chart(fig, use_container_width=True)

# -------------------------------
# GRÁFICO DE INGRESOS + AHORRO
# -------------------------------
df_total = pd.DataFrame([{
    "Mes": mes["Mes"],
    "Lønn": mes["Lønn"],
    "Studielån": mes["Studielån"],
    "Ahorro": mes["Ahorro"] + ahorro_extra
} for mes in data])

df_total_plot = df_total.melt(id_vars="Mes", var_name="Categoria", value_name="Monto")
fig2 = px.bar(df_total_plot,
              x="Mes",
              y="Monto",
              color="Categoria",
              color_discrete_map={"Lønn":"#005AA4","Studielån":"#4CAF50","Ahorro":"#FF5733"},
              title="Ingresos y Ahorro")
st.plotly_chart(fig2, use_container_width=True)
