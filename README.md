# EcoAvista

Catálogo educativo de la biodiversidad de Panamá. Permite explorar **3.512 especies** y **85 áreas protegidas** con fichas, fotografías acreditadas, filtros y un mapa interactivo.

| Vista | Qué puedes explorar |
| --- | --- |
| Especies | Buscar flora y fauna y consultar fichas, fotografías y fuentes. |
| Áreas protegidas | Filtrar por provincia o comarca, categoría de manejo y disponibilidad de inventarios. |
| Mapa | Cruzar áreas y relaciones documentadas con filtros de especie y grupo taxonómico. |

**Tecnologías:** Python, Flask, SQLite, Jinja y Leaflet. Los CSV del repositorio alimentan la base local. La inicialización puede repetirse para sincronizar los datos.

## Ejecutar en local

Instala Python 3 y clona el repositorio:

```bash
git clone https://github.com/aramys1/EcoAvista.git
cd EcoAvista
```

En Windows, desde PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe init_db.py
.\.venv\Scripts\python.exe -m flask --app app run
```

En macOS o Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python init_db.py
.venv/bin/python -m flask --app app run
```

Abre [127.0.0.1:5000](http://127.0.0.1:5000). El inicializador genera `instance/ecoavista.db` a partir de seis CSV. El mapa y las fotografías remotas dependen de la conexión a Internet. Las referencias fotográficas locales funcionan como respaldo.

## Estructura

| Ruta | Contenido |
| --- | --- |
| [`app.py`](app.py) | Vistas, consultas, filtros y búsqueda. |
| [`init_db.py`](init_db.py) | Carga de los CSV a SQLite. |
| [`data/`](data/) | Catálogos, relaciones, fuentes, créditos y geometrías. |
| [`templates/`](templates/) y [`static/`](static/) | Páginas, estilos, scripts e imágenes locales. |

Después de inicializar la base, puedes revisar la interfaz y la cobertura visual con `python comprobar_interfaz.py` y `python comprobar_cobertura_visual.py` desde el entorno virtual. `node comprobar_respaldo.js` verifica el comportamiento de las imágenes de respaldo.

## Datos y procedencia

Los inventarios de cuatro sitios se complementan con publicaciones y observaciones públicas enlazadas a GBIF. Una relación no representa un avistamiento ni permite estimar su probabilidad. Las áreas sin checklist siguen formando parte del catálogo geográfico.

83 coordenadas son centroides aproximados de MiAMBIENTE y dos son referencias de localidad STRI. No señalan entradas ni ubicaciones individuales de especies. Google Maps abre una búsqueda por nombre y categoría del área; el visitante debe comprobar el destino y el acceso.

La conservación nacional corresponde a la Resolución DM-0657-2016; las categorías desconocidas se explican únicamente en las fichas. Los nombres comunes documentados encabezan las fichas y tarjetas.

Los CSV imagenes_especies.csv e imagenes_lugares.csv mantienen una fila por registro, con fuente, URL, autor, condiciones, fecha y tipo de imagen. Todos los registros tienen cobertura visual. Las fotografías específicas tienen prioridad. Las especies sin foto propia usan referencias de su grupo. Cada área tiene una imagen local distinta, de campo o satelital, con créditos. Las fichas con dos vistas permiten alternarlas. Se etiquetan como referencias y las fichas identifican la especie realmente fotografiada. data/cobertura_fotografias.json distingue ambos tipos; data/fotografias_referenciales.csv enumera las referencias. No son ilustraciones ni imágenes generadas.

El mapa combina filtros de especie, grupo taxonómico, categoría de manejo, checklist y tipo de coordenada. Los grupos filtran relaciones documentadas, no todas las áreas donde podría vivir una especie. Las provincias y comarcas se obtienen mediante intersección de la geometría del área con la capa oficial Provincias_2024 de MiAMBIENTE. Las columnas provincias, provincia_fuente_url y provincia_metodo documentan el resultado. Puede haber varias regiones por área; los espacios marinos sin intersección terrestre conservan el campo vacío. El cruce usa geometrías simplificadas y no establece límites legales. La propiedad pública o privada no se infiere a partir de la categoría de manejo.

## Mantenimiento de fotografías

Los scripts catalogar_fotos.py y buscar_fotos_gbif.py consultan fuentes por lotes fuera de la navegación. exportar_fotografias.py consolida los resultados y pendientes; después ejecuta init_db.py. No se consultan servicios de imágenes desde Flask. No ejecutar preparar_visuales.py: corresponde a la etapa anterior de ilustraciones y sobrescribiría los registros fotográficos.

El catálogo de especies muestra 24 tarjetas por página y conserva los filtros al navegar. Lugares permite combinar nombre, provincia o comarca, categoría y checklist. Inicio destaca símbolos nacionales, especies endémicas y especies con una historia documentada.

Las fotos no necesitan haberse tomado en Panamá ni dentro de un parque asociado. tipo_visual=fotografia identifica una foto específica; tipo_visual=referencia identifica una referencia. nombre_confirmado conserva el nombre del sujeto fotografiado, que puede diferir del registro cuando la foto es referencial. Una foto no documenta avistamientos ni el lugar de captura.

Cada especie tiene además un respaldo fotográfico local en static/img/referencias/. Si falla la URL principal, se actualizan la imagen, su etiqueta y sus créditos. Las referencias siguen disponibles sin conexión; las fotografías remotas específicas, Leaflet y las teselas necesitan Internet. Los JSON referencias_grupos y referencias_paisajes registran las copias locales y su procedencia. No hay búsquedas de imágenes ni actualizaciones automáticas durante la navegación.

Para consolidar la carga, ejecuta `python exportar_fotografias.py` y luego `python init_db.py`.

## Actualizar observaciones y lecturas

Los datos de observaciones se sirven desde `data/observaciones_gbif.csv`. Para renovar la muestra, instala `requests shapely pyproj` en el entorno de mantenimiento, ejecuta `python importar_observaciones.py` y luego `python init_db.py`. La aplicación solo requiere Flask. Los límites geográficos proceden de la capa oficial y cada observación enlaza a su registro en GBIF. Las selecciones editoriales y lecturas específicas están en los JSON de guía y lecturas de `data/`.

## Equipo

Proyecto universitario del Grupo 3. Equipo: Alisson Aguirre, Leandro Barrios, Aramys Cedeño y Fabian Rodriguez.
