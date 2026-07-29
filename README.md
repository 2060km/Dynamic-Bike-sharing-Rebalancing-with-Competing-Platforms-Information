# Station Arrival and Departure Rate Instances

This folder provides station-level arrival and departure rate data for a dynamic bike-sharing rebalancing problem with competing platforms. The released instances cover two service zones: Zone 1 with 25 stations and Zone 2 with 39 stations. For each zone, the folder includes historical-average demand rates, 10-day demand instances, 2 p.m. initial inventory states, and truck travel-time matrices.

## Files

| File                                 | Description                                                                                                             |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `zone1_average_rates.csv`            | Zone 1 historical average arrival and departure rates at the station level.                                             |
| `zone2_average_rates.csv`            | Zone 2 historical average arrival and departure rates at the station level.                                             |
| `zone1_10day_demand_instances.csv`   | Zone 1 10-day arrival and departure demand instances used for policy evaluation.                          |
| `zone2_10day_demand_instances.csv`   | Zone 2 10-day arrival and departure demand instances used for policy evaluation.                          
| `zone1_simulated_10day_rates.csv`    | Zone 1 ten-day stream sampled directly from the simulation's test-case rate arrays.                                   |
| `zone2_simulated_10day_rates.csv`    | Zone 2 ten-day stream sampled directly from the simulation's test-case rate arrays.                                   |
| `zone1_2pm_inventory.csv`            | Zone 1 initial inventory states at the 2 p.m. rebalancing start time.                                                   |
| `zone2_2pm_inventory.csv`            | Zone 2 initial inventory states at the 2 p.m. rebalancing start time.                                                   |
| `zone1_truck_travel_time_matrix.csv` | Zone 1 truck rebalancing travel-time matrix between the depot and stations.                                             |
| `zone2_truck_travel_time_matrix.csv` | Zone 2 truck rebalancing travel-time matrix between the depot and stations.                                             |
| `instance_config.md`                 | Numerical parameters, including vehicle settings, station capacities, user-choice parameters, costs, and time settings. |

## Common Conventions

The rate files for the two zones follow the same column definitions and time conventions.

| Column                 | Meaning                                                                                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `zone`                 | Zone identifier, either `zone1` or `zone2`.                                                                                                                |
| `station_id`           | Station index, from `1` to `n`, where `n=25` for Zone 1 and `n=39` for Zone 2. These station IDs are used consistently across all released instance files. |
| `clock`                | Start time of the 5-minute interval, from `14:00` to `21:55`.                                                                                              |
| `arrival_focal`        | Arrival demand for the focal platform.                                                                                                                     |
| `arrival_competitor`   | Arrival demand for the competing platform.                                                                                                                 |
| `arrival_total`        | Total arrival demand, equal to `arrival_focal + arrival_competitor`.                                                                                       |
| `departure_focal`      | Departure demand for the focal platform.                                                                                                                   |
| `departure_competitor` | Departure demand for the competing platform.                                                                                                               |
| `departure_total`      | Total departure demand, equal to `departure_focal + departure_competitor`.                                                                                 |

The released demand-evaluation window is from `14:00` to `22:00` at a 5-minute resolution. Each station has 96 rows. The `clock` column gives the start time of each interval; for example, the row with `clock = 14:00` represents the interval `14:00`--`14:05`, and the final row with `clock = 21:55` represents `21:55`--`22:00`. Rebalancing operations remain limited to `14:00`--`20:00`.

The focal platform refers to the operator being optimized, while the competitor represents the aggregated rival platform.

## Historical-Average Rate Files

The files `zone1_average_rates.csv` and `zone2_average_rates.csv` provide historical average arrival and departure rates for each station and each 5-minute interval. The `14:00`--`22:00` demand-evaluation window is retained. Each file contains `n_stations × 96` rows.

## 10-Day Demand Instance Files

The files `zone1_10day_demand_instances.csv` and `zone2_10day_demand_instances.csv` provide 10 days of station-level arrival and departure demand instances used for policy evaluation.

| Column | Meaning                      |
| ------ | ---------------------------- |
| `day`  | Day index, from `1` to `10`. |

The `14:00`--`22:00` demand-evaluation window is retained. Each file contains `10 × n_stations × 96` rows.

Both ten-day files use the same day-seed sequence (`42 + day_index × 3` for
Zone 1; `42 + day_index × 666` for Zone 2). For each day, the full-day
`test_case` rate arrays are multiplied by reproducible, unit-mean Gamma
factors that capture shared day-level, station-level, and 30-minute demand
shocks, then counts are sampled from the perturbed rates. This retains the
historical-average rate as the unconditional mean but avoids a fixed-rate pure
Poisson stream. The released rows retain 14:00--22:00. Therefore
`zone*_10day_demand_instances.csv` is an exact duplicate of
`zone*_simulated_10day_rates.csv`.

## Initial Inventory States at 2 p.m.

The files `zone1_2pm_inventory.csv` and `zone2_2pm_inventory.csv` provide the initial inventory states at the start of the rebalancing window. The system evolves under demand before the 2 p.m. rebalancing start time, and the resulting 2 p.m. states are used as the initial inventory states for policy evaluation.

| Column                     | Meaning                                                             |
| -------------------------- | ------------------------------------------------------------------- |
| `day`                      | Day index, from `1` to `10`.                                        |
| `station_id`               | Station index, from `1` to `n`.                                     |
| `inventory_focal_2pm`      | Focal-platform inventory at the 2 p.m. rebalancing start time.      |
| `inventory_competitor_2pm` | Competitor-platform inventory at the 2 p.m. rebalancing start time. |

Each file contains `10 × n_stations` rows. All inventory values are within the corresponding station capacities.

## Truck Travel-Time Matrices

The files `zone1_truck_travel_time_matrix.csv` and `zone2_truck_travel_time_matrix.csv` provide the truck travel times used for rebalancing operations. Each file is a square matrix whose first row and first column are node labels:

* `0` denotes the truck depot;
* `1 .. n` denote stations.

Entry `(i,j)` gives the estimated truck travel time, in integer minutes, from node `i` to node `j`. Zone 1 contains 26 nodes, including the depot and 25 stations, while Zone 2 contains 40 nodes, including the depot and 39 stations.

The released matrices are derived from road-network distances under the operational speed assumptions adopted in the computational study. The fixed loading/unloading time at station stops is specified separately in the instance configuration file.

## Shared Instance Configuration

The file `instance_config.md` summarizes the numerical parameters shared across the released instances, including vehicle settings, depot information, station capacities, user-choice parameters, cost parameters, and time-horizon settings.
