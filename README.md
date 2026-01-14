# Spatial-Accessibility-Analysis-15-Minute-Living-Circle-in-Dongcheng-Beijing
This project quantitatively assessed the implementation of the ‘15-minute living circle’ initiative for residents in Beijing's Dongcheng District. Unlike traditional straight-line distance analysis, I employed topological network analysis to simulate actual resident activity patterns as closely as possible.

The methodology primarily utilised Python (OSMnx) to facilitate data extraction and computation, encompassing retail outlet distribution points and population density data. Graph theory algorithms were applied to calculate 15-minute (approximately 1000-metre) walking isochrones for stores. Concurrently, residential building distribution points were extracted to generate population density heatmaps, employing population distribution as a variable.

Overlaying these reveals a strong positive correlation between commercial supply and population demand along main thoroughfares, indicating that market mechanisms allocate sufficient resources in urban areas. However, significant spatial mismatches were identified within the hutongs of older neighbourhoods. Despite extremely high residential density, certain areas exhibit distinct service blind spots compared to main roads, where residents cannot access basic services within 15 minutes.

The QGIS mapping clearly reveals the limitations of macro-level planning, underscoring the necessity of micro-renewal in urban development. Considering solely the variables and issues identified in this project, future planning should prioritise embedding service points within these ‘blind spots’ to address residents' accessibility concerns.

![Python](https://img.shields.io/badge/Language-Python_3.8-blue)
![QGIS](https://img.shields.io/badge/GIS-QGIS_3.x-green)
![Analysis](https://img.shields.io/badge/Method-Network_Analysis-orange)

1. Project Background & Motivation

Within contemporary urban planning, the concept of the ‘15-minute Living Circle’ has garnered significant attention. This principle posits that the majority of residents should be able to access essential daily amenities within a short walking distance.

The selection of Dongcheng District in Beijing as the study area stems from my long-held view that the city uniquely blends cultural and commercial dynamics. This is particularly evident in its central zones, where highly modern commercial districts coexist with numerous historic hutongs. Crucially, having lived in Beijing for four years, I have firsthand experience of its substantial population density.

The core research question I aim to explore is this: if we measure the proximity of neighbourhood infrastructure—such as wet markets and convenience stores—based on actual walking distances, how well does this align with residential density?

This project seeks to transcend simplistic visualisation by moving beyond linear distance measurements. It endeavours to quantify the relationship between service provision and population demand, investigating whether spatial mismatches exist between the two.

2. Methodology & Workflow
My proposed design is as follows: leveraging GIS data to conduct network analysis and visualisation.

2.1 Data Extraction
The process primarily utilised the ‘osmnx’ Python library to interact with the OpenStreetMap API. This approach ensures the reproducibility of analytical results while facilitating easy extension to other regions upon project completion.
For instance, in road networks, the ‘network_type=“walk“’ layer is extracted to filter out motorways and tunnels inaccessible to pedestrians. Points of Interest (POIs) are primarily selected based on usage frequency, with convenience stores chosen here as representative examples of ‘daily living facilities’. Population density is represented through building footprints.

2.2 Network Analysis
I did not adopt a method centred on a specific location with circular expansion, as this approach favours straight-line distance calculations and is unsuitable for densely populated cities like Beijing.
Instead, the coordinate system was first projected to EPSG:3857, using metres as the unit to ensure computational accuracy. This guarantees precise metric calculations. Graph theory algorithms were then applied to calculate each outlet's service area, defined as the zone reachable within a 15-minute walk (approximately 1000 metres).

2.3 Spatial Overlay and Visualisation
To visually identify service blind spots in the final map, I overlaid two layers within QGIS for comparison.
The first layer, in light purple, depicted the street network accessible within 15 minutes. The second layer showed population density data. By overlaying these two datasets, areas of high population density lacking route network coverage were clearly identified as service blind spots.

3. Visualization Result

<img width="2787" height="4062" alt="北京8" src="https://github.com/user-attachments/assets/404017ef-ae26-499e-a4ae-3f99fdf5382c" />

The following conclusions may be drawn from the diagram above:

3.1 Coverage along major thoroughfares is relatively comprehensive, with areas adjacent to principal avenues exhibiting high coverage, forming a continuous service network.

3.2 Hutong areas exhibit greater service gaps, particularly in deep residential lanes where many zones lie beyond residents' 15-minute walking radius. This indicates persistent spatial disparities within Dongcheng District, Beijing, where residents of older, high-density communities likely have poorer access to amenities than those in modern housing estates.

4. Limitations and Future Research
As this constitutes a foundational independent project, the following limitations remain:

4.1 Population density data lacks precision. This project employed residential building density as an indicator of population distribution, assuming uniform population distribution within building clusters. This may introduce discrepancies from actual conditions.

4.2 The current analysis focuses solely on Dongcheng District. Residents in border areas may travel to neighbouring districts for shopping, a behaviour not incorporated into the model.

4.3. The algorithm remains simplified, not yet accounting for factors such as walking speed, traffic signal waiting times, and road surface conditions.

4.4. Should additional data become available in future, further research may incorporate demographic statistics. For instance, analysing whether elderly communities correlate with service gaps.

5. Technical Stack
Language: Python
Libraries: ‘osmnx’, 'networkx', 'geopandas'
Software: QGIS

Sample Code (Taking ‘Service Area Calculation’ as an example)

```python
import osmnx as ox
import networkx as nx

G = ox.graph_from_place("Dongcheng District, Beijing", network_type='walk')
G = ox.project_graph(G)
center_node = list(G.nodes())[0]
subgraph = nx.ego_graph(G, center_node, radius=1000, distance='length')
