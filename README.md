# australia-fires-analysis
import pandas as pd
import folium
from folium.plugins import HeatMap, MarkerCluster

# 1. Carga del dataset
df = pd.read_csv('1740162768135-fires_map.csv')

# Coordenadas centrales aproximadas para centrar los mapas
center_lat, center_lon = df['latitude'].mean(), df['longitude'].mean()

def get_color(brightness):
    """Función auxiliar para determinar el color según el brillo"""
    if brightness > 340:
        return 'red'
    elif brightness > 320:
        return 'orange'
    else:
        return 'yellow'

# --- MAPA 1: Mapa de Calor ---
m1 = folium.Map(location=[center_lat, center_lon], zoom_start=5)
heat_data = [[row['latitude'], row['longitude']] for index, row in df.iterrows()]
HeatMap(heat_data).add_to(m1)
print("Mapa 1 creado.")

# --- MAPA 2: Marcadores con Popups y colores ---
m2 = folium.Map(location=[center_lat, center_lon], zoom_start=5)
for _, row in df.iterrows():
    folium.Marker(
        location=[row['latitude'], row['longitude']],
        popup=f"Brillo: {row['brightness']}",
        icon=folium.Icon(color=get_color(row['brightness']), icon='fire')
    ).add_to(m2)
print("Mapa 2 creado.")

# --- MAPA 3: Agrupación (MarkerCluster) ---
m3 = folium.Map(location=[center_lat, center_lon], zoom_start=5)
marker_cluster = MarkerCluster().add_to(m3)
for _, row in df.iterrows():
    folium.Marker(
        location=[row['latitude'], row['longitude']],
        icon=folium.Icon(color=get_color(row['brightness']), icon='fire')
    ).add_to(marker_cluster)
print("Mapa 3 creado.")

# --- MAPA 4: Control de Capas por Satélite (Aqua vs Terra) ---
m4 = folium.Map(location=[center_lat, center_lon], zoom_start=5)
group_aqua = folium.FeatureGroup(name='Satélite Aqua (Azul)').add_to(m4)
group_terra = folium.FeatureGroup(name='Satélite Terra (Verde)').add_to(m4)

for _, row in df.iterrows():
    color = 'blue' if row['satellite'] == 'Aqua' else 'green'
    marker = folium.Marker(
        location=[row['latitude'], row['longitude']],
        icon=folium.Icon(color=color, icon='info-sign')
    )
    if row['satellite'] == 'Aqua':
        marker.add_to(group_aqua)
    else:
        marker.add_to(group_terra)

folium.LayerControl().add_to(m4)
print("Mapa 4 creado.")

# --- MAPA 5: Control de Capas por Brillo (Color) ---
m5 = folium.Map(location=[center_lat, center_lon], zoom_start=5)
group_red = folium.FeatureGroup(name='Brillo Alto (Rojo)').add_to(m5)
group_orange = folium.FeatureGroup(name='Brillo Medio (Naranja)').add_to(m5)
group_yellow = folium.FeatureGroup(name='Brillo Bajo (Amarillo)').add_to(m5)

for _, row in df.iterrows():
    color = get_color(row['brightness'])
    marker = folium.Marker(
        location=[row['latitude'], row['longitude']],
        icon=folium.Icon(color=color, icon='fire')
    )
    if color == 'red':
        marker.add_to(group_red)
    elif color == 'orange':
        marker.add_to(group_orange)
    else:
        marker.add_to(group_yellow)

folium.LayerControl().add_to(m5)
print("Mapa 5 creado.")

# Para visualizar un mapa específico, escribe su nombre (ej: m1, m2, m3, m4 o m5)
m5
