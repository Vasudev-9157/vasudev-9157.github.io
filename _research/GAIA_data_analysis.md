---
title: "Gaia Data Analysis: Constraining Cluster Properties"
layout: post
date: 2023-12-31
collaborato-rs: "Aditya Saran, Aryan Kumar, Vasudev Dubey, Tushar Kumar Jain, Saumya Aryan, and Vaibhav Jethwani"
---

## Overview

In this project, we aimed to analyze astrometric and photometric data from the European Space Agency's Gaia space observatory[cite: 4]. By accessing the Gaia Data Release 3 (DR3) via the ADQL interface on Python using the `astroquery.Gaia` package, we studied the characteristics of stars within specific Open and Globular clusters to arrive at qualitative results[cite: 4]. 

### Scientific Motivation

The Gaia observatory aims to build the most accurate map of our galaxy by mapping stellar positions, distances, and proper motions[cite: 4]. By studying the properties of star clusters, we can construct Hertzsprung-Russell (HR) diagrams to understand stellar evolution[cite: 13]. For Globular clusters, which contain the oldest known stars in our Galaxy, we can determine properties such as age and metallicity by fitting theoretical isochrones to the data[cite: 37, 38].

<hr>

## Methodology

### Data Extraction and Clustering
We collected data for the brightest stars using ADQL queries to filter for right ascension (RA), declination (DEC), parallax, proper motion (pmra, pmdec), and mean magnitudes[cite: 20]. To select actual cluster members and eliminate background stars, we employed the following steps:
* We filtered stars based on their clustering in the proper motion (`pmra` and `pmdec`) space[cite: 20, 21].
* We plotted histograms of the stellar distances from Earth and fitted a Gaussian distribution to the data[cite: 21].
* We selected member stars by isolating those that fell within 3 times the standard deviation around the mean distance[cite: 21].

### HR Diagrams and Isochrone Fitting
We calculated the `BP-RP` color indices to represent stellar temperature and plotted them against the absolute magnitude to generate HR diagrams[cite: 22, 23]. 
* For Open Clusters, we determined the fraction of different spectral types (O, B, A, F, G, K, M) residing within the clusters[cite: 23].
* For Globular Clusters, we mapped theoretical Isochrones—which are curves on the HR diagram representing a stellar population of the same age and metallicity—to the generated HR diagrams[cite: 38]. 
* By identifying the best-fit isochrone, we estimated the cluster's age and metallicity, and we used the apparent-absolute magnitude relation to calculate its distance from Earth[cite: 40].

<hr>

## Results

### Analyzed Star Clusters
We successfully analyzed several clusters, distinguishing their members from background stars:
* The Open Clusters studied include the Beehive cluster, Butterfly cluster (M6), Christmas Tree cluster (NGC 2264), King Cobra cluster (M67), M34, M35, M25, and M23[cite: 20]. 
* The Globular Clusters studied include the M3 (NGC 5272) cluster, Omega Centauri cluster, NGC 6752 cluster, and 47 Tucanae[cite: 6, 38].

### Key Findings
By comparing theoretical isochrones to our HR diagrams, we obtained precise properties for the Globular clusters:
* For the M3 Cluster, our best-fit isochrone indicated an age of 11.5 billion years and a metallicity of -1.2 dex[cite: 40].
* The calculated distance for the M3 Cluster was 10 kpc, which correctly corresponds to the actual value[cite: 40].
* For the NGC 6752 Cluster, the isochrone fitting yielded an age of 12 billion years and a metallicity of -1.5 dex[cite: 44]. 
* Using the magnitude-distance relation, we estimated the distance of the NGC 6752 cluster to be 5 kpc, which is close to the actual value[cite: 45].

<hr>

## Full Report

📄 <a href="/assets/research/gaia_globular_cluster_analysis_report.pdf">Download the full research report (PDF)</a>

Please refer to the file gaia_globular_cluster_analysis_report.pdf for a comprehensive overview of the methods, ADQL queries, fraction of spectral types, and full HR diagrams for all analyzed clusters.

<hr>

## Project Contributors
* **Authors**: Aditya Saran, Aryan Kumar, Vasudev Dubey, Tushar Kumar Jain, Saumya Aryan, and Vaibhav Jethwani[cite: 3]
* **Organization**: Krittika - The Astronomy Club of IIT Bombay[cite: 3]

</article>