# Clustering-Dark-Fleet-Fishing-Activity

## Introduction
The objective of this analysis is to find hidden patterns in vessel behavior. Illegal, Unreported, and Unregulated (IUU) fishing often involves vessels turning off automatic identification system (AIS) trackers or moving in erratic patterns to avoid detection. By processing geospatial data, using K-Means clustering to segment vessels into groups based on their movement patterns, we'll be able to identify anomalous clusters vs normal fishing behavior. The analysis includes: unsupervised learning (clustering), geospatial data handling, visualization, and pattern recognition. The two datasets used are from the Global Fishing Watch organization, specifically their Anonymized AIS Training dataset, and Welch et al. (2022). 

## Data Sources
The data utilized in this project was sourced from **[Global Fishing Watch](https://globalfishingwatch.org/)**:
1. Anonymized AIS Training Data: High-resolution tracking data including timestamps, coordinates, speed, and course.
2. Welch et al. (2022) Dataset: Data focused explicitly on suspected AIS disabling and anomalous events, segmented by fishing gear type.

## Methodology & Technical Approach
1. Data Pre-processing: Handled 28.5M+ rows of data, converting Unix epoch timestamps to readable datetime objects and sorting chronologically by individual vessel (MMSI) to track sequential movement.
2. Feature Engineering: Derived behavioral metrics from raw geospatial data:
   * `speed_change`: Absolute difference in knots between pings.
   * `course_change`: Angular velocity/turning radius to detect erratic circling vs. straight-line transit.
   * `time_diff_hours`: To identify "dark" periods.
   * `distance_from_shore`: To contextualize where the behavior is occurring.
3. Feature Scaling: Applied `StandardScaler` to balance the weight of massive geographical distances against smaller speed metrics.
4. Unsupervised Learning: Utilized K-Means Clustering (Elbow method optimized to `k=4`) to group vessels based entirely on mathematical movement profiles without prior labeling.

## Feature Engineering & Scaling
Cluster Inisghts
- Cluster 0 - (Open Ocean) High, consistent speeds (~7.5 knots), minimal course changes occurring far from shore, straight lines to or from fishing grounds.
- Cluster 1 - (Coastal/Slow) Lower speeds (~3.1 knots) with steady courses, operating closest to land. Likely represents vessels navigating near-shore waters, entering/leaving ports, or laying longlines.
- Cluster 2 - (Anomalies) Impossible average speeds (44+ knots), erratic movements. This cluster isolates anomalous tracking data, strongly indicating intentional AIS/GPS manipulation.
- Cluster 3 - (Active Fishing) Slow speeds (~2.9 knots) with massive, continuous course changes, indicative of trawling, etc.

## Visualizations
<img width="1638" height="904" alt="Screenshot 2026-03-16 at 10 06 35 AM" src="https://github.com/user-attachments/assets/fb287a76-03ce-4e6f-bac8-ce1fa847275f" />
<img width="953" height="926" alt="Screenshot 2026-03-16 at 10 07 35 AM" src="https://github.com/user-attachments/assets/e71983f6-51f4-4faf-afe2-a5990611998c" />

## Conclusion
Illegal, Unreported, and Unregulated (IUU) fishing is one of the most important challenges in ocean conservation. Because those doing illegal fishing actively attempt to hide their behavior by disabling trackers or spoofing GPS data, traditional rules-based monitoring would be insufficient. 

Unsupervised Machine Learning (K-Means Clustering) was applied to over 28 million rows of Global Fishing Watch AIS data. By engineering behavioral features (course variability, speed changes, and distance from shore), the model segmented the global fleet into distinct behavioral profiles.
- Automated Behavior Detection: The model identified the signature maneuverings of active fishing (Cluster 3) and standard transiting (Clusters 0 & 1).
- Anomaly Isolation: Most importantly, the algorithm isolated Cluster 2, a subset of data points exhibiting physically impossible speeds and erratic course changes. In the context of maritime tracking, this cluster highlights vessels likely utilizing AIS spoofing to mask their true locations.
By mapping these anomalies, authorities can investigate targeted, algorithmically generated high-risk zones.

While this unsupervised learning model successfully isolated behavioral patterns, a more comprehensive system could build upon these points:
- Cross-Reference with Marine Protected Areas (MPAs): The next logical step is to perform a spatial join between our anomalous cluster (Cluster 2) and global MPAs. Are vessels intentionally spoofing their GPS, specifically when approaching protected waters?
- Vessel Profiling: Group the anomaly cluster by `gear_type_from_file` to determine if specific types of fishing vessels (e.g., drifting longlines vs. trawlers) are more likely to engage in AIS manipulation.
- Time-Series Forecasting: Transition from unsupervised clustering to supervised learning. By analyzing the "transiting" behaviors leading up to a "dark" event, we could train an XGBoost or Random Forest model to predict when and where a vessel is likely to turn off its tracker before it actually happens.
