

from PyQt5 import *

import datetime
import xml.etree.ElementTree
import time
import shutil
import os

import requests
from bs4 import BeautifulSoup
import json

import wikipedia #API 

from qgis.PyQt.QtGui import QImage, QPainter, QColor

############# 1 ÈRE PARTIE

# chemin des données 
myPath = "/Users/mathissuzanne/Desktop/projet_programmation/"  #dossier de l'ordinateur

date = datetime.date.today()
aujourdhui_en = str(date)
aujourdhui_fr = date.strftime("%d/%m/%Y")

myBoldFont=QtGui.QFont('Futura', 11)
myBoldFont.setBold(True)

myTitleBoldFont=QtGui.QFont('Futura', 24)
myTitleBoldFont.setBold(True)

myMetaFont=QtGui.QFont('Futura', 8)
myMetaFont.setItalic(True)

mesCopyright = "© OpenStreetMap and contributors"
monUser = 'Mathis Suzanne'  

# Prepare le projet et la génération du layout
project = QgsProject.instance()
iface.mapCanvas().refresh()
manager = project.layoutManager()

#pour eviter d'avoir les mêmes couches pendant l'execution du code
project.removeAllMapLayers()
project.clear()
time.sleep(1)
iface.mapCanvas().refresh()

#projection du projet/CRS
crs = QgsCoordinateReferenceSystem.fromEpsgId(4326) 
project.setCrs(crs)
project.setEllipsoid('EPSG:4326')
time.sleep(1)
iface.mapCanvas().refresh()

#  --> On vient créer les dossiers dans lesquelles certaines productions vont être stockées
_cartes = myPath + '_cartes'
if os.path.isdir(_cartes) == True:
    shutil.rmtree(_cartes)
if os.path.isdir(_cartes) == False:
    os.mkdir(_cartes) #on vient créer le dossier pour stockers les futures cartes produites en pdf

# Dossier stations_communes
_stations_communes = myPath + '_stations_communes'
if os.path.isdir(_stations_communes) == True: # Si le dossier existe → on le supprime (pour éviter des données obsolètes, etc.
    shutil.rmtree(_stations_communes)
if os.path.isdir(_stations_communes) == False: # Ensuite → on le recrée toujours vide
    os.mkdir(_stations_communes) #on vient créer le dossier pour stockers les couches intermédiaires

time.sleep(1) #sécurité pour éviter les erreurs d'accès

# For OSM
osm_url = "type=xyz&url=http://tile.openstreetmap.org/{z}/{x}/{y}.png" #usage de base, pas besoin de modifier
osm = QgsRasterLayer(osm_url, "OpenStreetMap", "wms") #permet juste d'obtenir un fond de carte OSM

# Path of layers --> on vient appeler nos couches 
    #On créer d'abord une variable qui va contenir la couche
    # bien vérifier les chemins d'accès : On ajoute le chemin relatif après myPath(qui est le nom donné au chemin principal)
    #l'avant dernier terme va être le nom de couche qui va s'afficher dans la carte QGIS, on peut mettre des espaces, etc. 
    #Ogr permet juste à QGIS de lire les données vectorielles
    
stations = QgsVectorLayer(myPath + 'Couches_sources/metro_idf.geojson', 'Stations', 'ogr') 
lignes = QgsVectorLayer(myPath + 'Couches_sources/Lignes_de_transport.geojson', 'Lignes de métro', 'ogr') 
communes = QgsVectorLayer(myPath + 'Couches_sources/communes_idf.geojson', 'Communes', 'ogr')
image_path = "/Users/mathissuzanne/Desktop/projet_programmation/image/logo_master.png"  # ton image

# Open layers --> Pour que les couches s'affichent
project.addMapLayer(osm) #Ajoute le fond de carte OpenStreetMap
osm.setOpacity(0.75) #Rend OSM transparent pour mieux voir les couches vectorielles 
#--> mettre OSM en premier pout être sûr qu'elle soit bien en fond de carte
# C’est parce que QGIS gère les couches raster et vecteur différemment et l’ordre des couches n’est pas strictement le même que celui des objets vectoriels.
project.addMapLayer(communes)
project.addMapLayer(lignes)
project.addMapLayer(stations) #--> on remplace la parenthèse par le nom des variables données dans la définition des couches 


# Supression des doublons dans la couche station --> version simple, possibilité d'effectué une fusion si nécessaire
print("\n Suppression des doublons dans 'stations'…")

layer = stations   # couche d'origine défini ligne 84

seen = {}
ids_to_delete = []

for f in layer.getFeatures():
    nom = f["nom_gares"] #on supprime les doublons par rapport à ce champs

    if nom not in seen:
        seen[nom] = f.id()   # garder le premier
    else:
        ids_to_delete.append(f.id())   # doublon -> suppression

if ids_to_delete:
    layer.startEditing()
    layer.deleteFeatures(ids_to_delete)
    layer.commitChanges()
    print(f"{len(ids_to_delete)} doublons supprimés dans 'stations'.")
else:
    print("Aucun doublon trouvé dans 'stations'.")

#index spatiale pour une execution plus rapide de la jointure (bcp d'entité)
communes.dataProvider().createSpatialIndex()

stations_communes_path = _stations_communes + r'\\stations_communes.shp'

# ---- Jointure spatiale : ajouter les communes aux stations
import processing

print("\nJointure spatiale : communes → stations")

params = {
    'INPUT': stations,
    'JOIN': communes,
    'PREDICATE': [0],            # intersects = point dans la commune
    'JOIN_FIELDS': ['libelle'],  # champ de la commune, à ajouter dans les stations
    'METHOD': 1,
    'DISCARD_NONMATCHING': False,
    'PREFIX': '',
    'OUTPUT': 'memory:stations_communes'
}

# LANCER LE GEOTRAITEMENT
res = processing.run("native:joinattributesbylocation", params)

# RÉCUPÉRER LA VRAIE COUCHE ISSUE DU TRAITEMENT
stations_communes = res['OUTPUT']
stations_communes.setName("Stations")

# Nettoyage
project.removeMapLayer(stations)

# Ajouter la couche CORRECTE
project.addMapLayer(stations_communes)




############# 2 ÈME PARTIE 

# 4. Cloner pour sélection
#Créer une copie indépendant pour la modifier/ 
mes_stations = project.mapLayersByName("Stations")[0]
project.addMapLayer(mes_stations)             # ajoute la couche au projet

#copie de la couche layer mes_stations
station_unique = mes_stations.clone()
station_unique.setName('Pour sélection')
project.addMapLayer(station_unique) 

# Ordre d'affichage des couches
root = project.layerTreeRoot()
root.setHasCustomLayerOrder (True)
order = root.customLayerOrder()
order.insert(0, order.pop(order.index(station_unique)))
order.insert(1, order.pop(order.index(mes_stations)))
order.insert(2, order.pop(order.index(lignes)))
order.insert(3, order.pop(order.index(communes)))
order.insert(4, order.pop(order.index(osm)))
root.setCustomLayerOrder( order )

    
#### SYMBOLOGIES ####

# Symbologie lignes selon route_color
from qgis.core import QgsRendererCategory, QgsCategorizedSymbolRenderer, QgsLineSymbol

def set_line_symbology(layer, field="route_color"):
    idx = layer.fields().indexOf(field)
    if idx < 0: return
    categories = []
    for val in layer.uniqueValues(idx):
        color = "#" + str(val).split(',')[0].strip() if val else "#808080"
        symbol = QgsLineSymbol.createSimple({'line_style': 'solid', 'line_width': '1', 'color': color})
        categories.append(QgsRendererCategory(val, symbol, str(val)))
    renderer = QgsCategorizedSymbolRenderer(field, categories)
    layer.setRenderer(renderer)
    layer.triggerRepaint()
    iface.layerTreeView().refreshLayerSymbology(layer.id())

set_line_symbology(lignes)

# --- Symbologie communes 
symbol_communes = QgsFillSymbol.createSimple({
    'color': '250,250,250,80',   # A = 0 transparent → 255 opaque
    'outline_color': '0,0,0',
    'outline_width': '0.5',
    'outline_style': 'dot' 
})

communes.setRenderer(QgsSingleSymbolRenderer(symbol_communes))
communes.triggerRepaint()
iface.layerTreeView().refreshLayerSymbology(communes.id())

# Zoom sur les stations

extent_mes_stations = mes_stations.extent()
iface.mapCanvas().setExtent(extent_mes_stations)
iface.mapCanvas().refresh()
time.sleep(0.5)



############# 3 ÈME PARTIE 
import random

# Date du jour
aujourdhui_en = datetime.datetime.today().strftime('%Y-%m-%d')

# Récupérer les features de la couche stations
jeuDeTest = list(mes_stations.getFeatures())  

# Choisir 3 stations aléatoires
stations_selectionnees = random.sample(jeuDeTest, 3) #Cela vient sélectionner trois stations au hasard à chaque boucle

# Parcourir 3 premières stations aléatoires seulement
for feat in stations_selectionnees :
    nom_station = feat['nom_gares']
    nom_lignes = feat['indice_lig'] 
    commune = feat['libelle']

    layoutName = str(nom_station)
    print('\n' + layoutName.replace("'", '') + ' : OK !')
    
     # trier la couche sommet unique
    expr_filtre = u"nom_gares = '{}'".format(nom_station)
    station_unique.setSubsetString(expr_filtre)
    
     
    station_unique.setName(layoutName)
    
     # symbologie station unique 
    symbol_station_unique = QgsMarkerSymbol.createSimple({'name': 'Circle', 'color': '224, 123, 40', 'outline_color': '189, 128, 48', 'outline_width' : '0.8', 'size': '8'})
    station_unique.renderer().setSymbol(symbol_station_unique)
    station_unique.triggerRepaint()

    iface.layerTreeView().refreshLayerSymbology(station_unique.id())
    iface.mapCanvas().refresh()
    
        # --- Étiquettes DES STATIONS : différenciées ---
    # Pour la station sélectionnée (station_unique)
    StationUniqueLabelSettings = QgsPalLayerSettings()
    StationUniqueLabelSettings.fieldName = 'nom_gares'
    StationUniqueLabelSettings.enabled = True

    stationUniqueText = QgsTextFormat()
    stationUniqueText.setFont(QFont('Futura', 12))
    stationUniqueText.setSize(12)
    stationUniqueText.setColor(QColor(224, 123, 40))  # couleur orange vif pour la station unique

    # Contour blanc
    buffer_unique = QgsTextBufferSettings()
    buffer_unique.setEnabled(True)
    buffer_unique.setSize(1.5)
    buffer_unique.setColor(QColor(248, 244, 238))
    stationUniqueText.setBuffer(buffer_unique)

    StationUniqueLabelSettings.setFormat(stationUniqueText)
    stationUniqueLabeling = QgsVectorLayerSimpleLabeling(StationUniqueLabelSettings)
    station_unique.setLabeling(stationUniqueLabeling)
    station_unique.setLabelsEnabled(True)
    station_unique.triggerRepaint()
    
     # Filter la couche station
    expr_exclusion = u"nom_gares <> '{}'".format(nom_station)
    mes_stations.setSubsetString(expr_exclusion)
    
    # Renomer la station dans la légende
    mes_stations.setName('Autres stations')
    

    # symbologie station
    symbol_mes_stations = QgsMarkerSymbol.createSimple({'name': 'Circle', 'color': '146, 121, 65', 'outline_color': '134, 111, 52', 'outline_width' : '0.8', 'size': '5'})
    mes_stations.renderer().setSymbol(symbol_mes_stations)
    mes_stations.triggerRepaint()
    
    iface.layerTreeView().refreshLayerSymbology(mes_stations.id())
    iface.mapCanvas().refresh()
    
        # Pour les autres stations (mes_stations)
    OtherStationsLabelSettings = QgsPalLayerSettings()
    OtherStationsLabelSettings.fieldName = 'nom_gares'
    OtherStationsLabelSettings.enabled = True
    otherStationsText = QgsTextFormat()
    otherStationsText.setFont(QFont('Futura', 8))
    otherStationsText.setSize(8)
    otherStationsText.setColor(QColor(146, 121, 65))  # couleur plus douce pour les autres stations

    # Contour blanc
    buffer_other = QgsTextBufferSettings()
    buffer_other.setEnabled(True)
    buffer_other.setSize(0.6)
    buffer_other.setColor(QColor(248, 244, 238))
    otherStationsText.setBuffer(buffer_other)

    OtherStationsLabelSettings.setFormat(otherStationsText)
    otherStationsLabeling = QgsVectorLayerSimpleLabeling(OtherStationsLabelSettings)
    mes_stations.setLabeling(otherStationsLabeling)
    mes_stations.setLabelsEnabled(True)
    mes_stations.triggerRepaint()

    iface.mapCanvas().refresh()
    
    # Supprimer layout existant si déjà présent
    layouts_list = manager.printLayouts()
    for l in layouts_list:
        if l.name() == layoutName:
            manager.removeLayout(l)

    # Generer un layout vide
    layout = QgsPrintLayout(project)
    layout.initializeDefaults()
    layout.setName(layoutName)
    manager.addLayout(layout)

    # charger une carte vide
    map = QgsLayoutItemMap(layout)
    map.setRect(20, 20, 20, 20)

    # Zoom sur la station unique 
    extent = station_unique.extent()
    iface.mapCanvas().setExtent(extent)
    iface.mapCanvas().zoomScale(20000)
    iface.mapCanvas().refresh()
    
    # Zoom sur la station unique (forcer le zoom)
    map.setExtent(iface.mapCanvas().extent())
    map.setScale(100000)

    # Layout
    layout.addLayoutItem(map)

    # Redimensionner la carte 
    map.attemptMove(QgsLayoutPoint(5, 27, QgsUnitTypes.LayoutMillimeters))
    map.attemptResize(QgsLayoutSize(220, 178, QgsUnitTypes.LayoutMillimeters))
    map.setFrameEnabled(True)
    
     # Customiser la légende 
    tree_layers = project.layerTreeRoot().children()
    checked_layers = [layer.name() for layer in tree_layers if layer.isVisible()]
    layers_to_remove = [layer for layer in project.mapLayers().values() if layer.name() not in checked_layers]
    legend = QgsLayoutItemLegend(layout)
    legend.setTitle('Légende')
    layout.addLayoutItem(legend)
    legend.attemptMove(QgsLayoutPoint(230, 30, QgsUnitTypes.LayoutMillimeters))

    legend.setAutoUpdateModel(False)
    model = legend.model()
    group = model.rootGroup()

# supprimer les couches dans la légende 
    for layer in [osm, stations, lignes]: 
        try:
            group.removeLayer(layer)
        except:
            pass

    legend.setAutoUpdateModel(False) 
    m = legend.model()
    g = m.rootGroup()
    for l in layers_to_remove:
        g.removeLayer(l)

    g.removeLayer(osm)
    legend.adjustBoxSize()
    
    # Fonction pour remplacer les accents pour ParisMetro
    def sanitize_text_for_parismet(text):
        replacements = {
            'é': 'e',
            'è': 'e',
            'ê': 'e',
            'à': 'a',
            'ô': 'o',
            'ç': 'c',
            'î': 'i',
            'ù': 'u',
            'É': 'E',
            'À': 'A',
            'Ô': 'O'
        }
        for k, v in replacements.items():
            text = text.replace(k, v)
        return text
    
    # Titre
    title = QgsLayoutItemLabel(layout)
    title_text = sanitize_text_for_parismet('Station ' + layoutName)  # <- ici
    title.setText(title_text)
    title.setFont(QFont("ParisMetro", 30))
    title.setFontColor(QColor(82, 80, 55))
    title.adjustSizeToText()
    layout.addLayoutItem(title)
    title.attemptMove(QgsLayoutPoint(5, 4, QgsUnitTypes.LayoutMillimeters))
    title.attemptResize(QgsLayoutSize(250, 20, QgsUnitTypes.LayoutMillimeters))
     
    # Sous-titre          
    subtitle = QgsLayoutItemLabel(layout)
    subtitle.setText('Commune de ' + commune)   #ajouter commune pour jointure
    subtitle.setFont(QFont('Futura', 17))
    subtitle.setFontColor(QColor(136, 120, 72))
    subtitle.adjustSizeToText()
    layout.addLayoutItem(subtitle)
    subtitle.attemptMove(QgsLayoutPoint(5, 17, QgsUnitTypes.LayoutMillimeters))
    subtitle.attemptResize(QgsLayoutSize(220, 20, QgsUnitTypes.LayoutMillimeters))
    
    # Placement copy right
    meta1 = QgsLayoutItemLabel(layout)
    meta1.setText(mesCopyright + ' (' + monUser + ')')
    meta1.setFont(myMetaFont)
    meta1.adjustSizeToText()
    layout.addLayoutItem(meta1)
    meta1.attemptMove(QgsLayoutPoint(20, 196, QgsUnitTypes.LayoutMillimeters))
    meta1.attemptResize(QgsLayoutSize(204, 8, QgsUnitTypes.LayoutMillimeters))
    meta1.setHAlign(Qt.AlignRight)
    
    #Autre placement
    meta2 = QgsLayoutItemLabel(layout)
    meta2.setText('Stations de Métro - Carte générée le ' + aujourdhui_fr + ' avec QGIS ' + Qgis.QGIS_VERSION)
    meta2.setFont(myMetaFont)
    meta2.adjustSizeToText()
    layout.addLayoutItem(meta2)
    meta2.attemptMove(QgsLayoutPoint(20, 200, QgsUnitTypes.LayoutMillimeters))
    meta2.attemptResize(QgsLayoutSize(204, 8, QgsUnitTypes.LayoutMillimeters))
    meta2.setHAlign(Qt.AlignRight)
    
     # Échelle 
    scalebar = QgsLayoutItemScaleBar(layout)
    scalebar.setStyle('Single Box')
    scalebar.setUnits(QgsUnitTypes.DistanceMeters)
    scalebar.setNumberOfSegments(2)
    scalebar.setNumberOfSegmentsLeft(0)
    scalebar.setUnitsPerSegment(250)
    scalebar.setLinkedMap(map)
    scalebar.setUnitLabel('mètres')
    scalebar.setFont(QFont('Futura', 12))
    scalebar.update()
    layout.addLayoutItem(scalebar)
    scalebar.attemptMove(QgsLayoutPoint(10, 188, QgsUnitTypes.LayoutMillimeters))
    
    # Insérer l'image
    image_item = QgsLayoutItemPicture(layout)
    image_item.setPicturePath(image_path)
    layout.addLayoutItem(image_item)
    image_item.attemptMove(QgsLayoutPoint(250, 4, QgsUnitTypes.LayoutMillimeters))
    image_item.attemptResize(QgsLayoutSize(40, 40, QgsUnitTypes.LayoutMillimeters)) # adapte la taille à ton rectangle
    image_item.setZValue(1000)  # pour être devant les autres objets
    
     # Wikipedia summary
    myWikiContent = ''
    try:
        wikipedia.set_lang("fr")

        # Essayer la page exacte "Nom (métro de Paris)" afin de ne pas avoir d'ambiguité dans les résultats. 
        titre_station = f"{layoutName} (métro de Paris)" 

        try:
            page = wikipedia.page(titre_station)
        except:
            # Sinon, essayer la page simple
            page = wikipedia.page(layoutName)

        # Vérification stricte : c’est une station SEULEMENT si "(métro de Paris)" dans le titre
        if "(métro de Paris)" not in page.title:
            myWikiContent = ''

        else:
            # On récupère le résumé
            myWikiContent = wikipedia.summary(page.title, sentences=3)

            # Nettoyage du texte
            myWikiContent = myWikiContent.replace('== Géographie ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Description ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Toponymie ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Notes et références ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Annexes ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Situation ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Histoire ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Caractéristiques ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('== Situation et accès ==', '').replace('\n\n', '\n')
            myWikiContent = myWikiContent.replace('\n\n', '\n')

        print(myWikiContent.replace("'", ""))

    except Exception as e:
        print("Problème Wikipédia :", e)
        myWikiContent = ''

    # Placement du texte wikipedia dans la mise en page de la carte
    if myWikiContent != '':
        TextCustom = QgsLayoutItemLabel(layout)
        TextCustom.setText("Informations Wikipédia ")
        TextCustom.setFont(myBoldFont)
        layout.addLayoutItem(TextCustom)
        TextCustom.attemptMove(QgsLayoutPoint(230, 73, QgsUnitTypes.LayoutMillimeters))
        TextCustom.attemptResize(QgsLayoutSize(65, 100, QgsUnitTypes.LayoutMillimeters))

        TextCustom = QgsLayoutItemLabel(layout)
        TextCustom.setText(myWikiContent)
        TextCustom.setFont(QFont('Futura', 11))
        layout.addLayoutItem(TextCustom)
        TextCustom.attemptMove(QgsLayoutPoint(230, 80, QgsUnitTypes.LayoutMillimeters))
        TextCustom.attemptResize(QgsLayoutSize(65, 100, QgsUnitTypes.LayoutMillimeters))

    if myWikiContent == '':
        TextCustom = QgsLayoutItemLabel(layout)
        TextCustom.setText('')
        TextCustom.setFont(QFont('Futura', 11))
        layout.addLayoutItem(TextCustom)
        TextCustom.attemptMove(QgsLayoutPoint(230, 80, QgsUnitTypes.LayoutMillimeters))
        TextCustom.attemptResize(QgsLayoutSize(65, 100, QgsUnitTypes.LayoutMillimeters))
    
    # PDF Export
    manager = project.layoutManager()
    layout = manager.layoutByName(layoutName)
    if layout is not None:
        exporter = QgsLayoutExporter(layout)
        export_path = os.path.join(myPath, "_cartes", f"{aujourdhui_en}-{layoutName}.pdf")
        os.makedirs(os.path.dirname(export_path), exist_ok=True)
        result = exporter.exportToPdf(export_path, QgsLayoutExporter.PdfExportSettings())
        if result == QgsLayoutExporter.Success:
            print(f"✅ Export PDF réussi : {export_path}")
        else:
            print(f"❌ Échec de l'export PDF pour {layoutName}")
    else:
        print(f"⚠️ Layout '{layoutName}' introuvable !")
        
    
