Nairobi National Park: Wildlife Dispersal Zone & Infrastructure Encroachment Analysis

Interactive Web Map<img width="3508" height="2480" alt="NNP_Dispersal_Enroachment_Analysis" src="https://github.com/user-attachments/assets/452c1744-02d6-4f1d-a1eb-ecf7d3f75d3b" />


🔗 Explore the Live ArcGIS Online Web Map

Project Overview

Rapid urban expansion and transport infrastructure development in the Nairobi metropolitan region threaten seasonal wildlife movement between Nairobi National Park and the Athi-Kapiti plains. This spatial analysis models the immediate 15 km wildlife dispersal zone surrounding the park and quantifies the area directly impacted within 500 meters of major highways and the Standard Gauge Railway (SGR).

Key Findings

* Total 15 km Wildlife Dispersal Zone: 1,735.42 km²
* Impacted Zone (≤500 m from Major Roads & SGR): 491.42 km² (28.32%)
* Spatial Conclusion: Nearly one-third of the immediate dispersal zone faces direct transport corridor disturbance, creating critical ecological pinch points along the northern urban edge and the eastern/southern A104, A109, and SGR corridors.

Methodology & Tools

* Software: ArcGIS Pro & ArcGIS Online
* Coordinate Reference System: WGS 84 / UTM Zone 37S (EPSG:32737)
* Geoprocessing Workflow:
	1. Clipped national protected area, road, and railway layers to Nairobi, Kajiado, and Machakos counties (Pairwise Clip).
	2. Filtered major road classes (motorway, trunk, primary, secondary) and merged them with the railway network (Merge).
	3. Generated a 15 km geodesic dispersal buffer around Nairobi National Park and a 500 m geodesic disturbance buffer around major transport corridors (Pairwise Buffer).
	4. Intersected both zones (Pairwise Intersect) and calculated geodesic areas in square kilometers (Calculate Geometry).

Data Sources

* Protected Areas: UNEP-WCMC World Database on Protected and Conserved Areas (WDPCA)
* Transport Networks: Humanitarian OpenStreetMap Team (HOT) — Kenya Roads & Railways
* Administrative Boundaries: OCHA / IEBC Kenya Subnational Boundaries

Deliverables

* High-Resolution Print Layout (PDF - 300 DPI)
* Map Preview (PNG - 300 DPI)
