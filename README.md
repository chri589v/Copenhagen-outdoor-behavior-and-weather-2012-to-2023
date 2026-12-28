# Copenhagen Outdoor Behavior and Weather From 2012 to 2023

This project examines outdoor behavior in Copenhagen. The repository includes original and processed datasets, as well as code and two descriptive visualizations. The repository only contains data for which permission to share publicly has been granted.

## Key variables

- Outdoor durations: estimated mean hours spent at parks/nature areas and harbor baths/beaches during summer.
- `mean_pedestrian_satisfaction`: estimated annual mean score (from 1–5).
- `car`: millions of (person) kilometers traveled by car per weekday.
- `mean_temp`: mean summer temperature (in °C).
- `rainy_days`: days with ≥1 mm precipitation during summer.

## Data and attribution

- **City Life and Pedestrian data:** Provided by the City of Copenhagen (KK).
  The city allows public sharing, provided it is credited as the source.

- **Traffic data:** Provided by the City of Copenhagen (KK).
  The dataset is KK's extract from TU data. Please cite KK while acknowledging TU as the original source.

- **Weather data:** Retrieved from the Danish Meteorological Institute (DMI).
  If you want to reuse the data, please credit DMI. And if you want to collect additional or different data through
  DMI's Open Data API, make sure to respect DMI's rate limit of 500 requests per 5 seconds.
  DMI also recommends using `opendataapi.dmi.dk` as the hostname.

## Visualizations

![Duration of Copenhageners' stay](kk/kk_urban_dev_data/Duration%20of%20Copenhageners%27%20stay%20graph.png)

![Pedestrian satisfaction](kk/kk_urban_dev_data/Copenhageners%27%20satisfaction%20with%20being%20a%20pedestrian%20in%20their%20local%20area%20graph.png)

## Documentation

Please refer to the Data Report for a detailed explanation of how data were collected, processed and analyzed. The Data Report also outlines methodological decisions and limitations.
