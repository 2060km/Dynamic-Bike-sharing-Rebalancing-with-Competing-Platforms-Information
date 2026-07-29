# Instance Configuration

This file summarizes the experimental settings shared across the released instances. These settings accompany the station-level data files, including historical-average demand rates, 10-day demand instances, 2 p.m. initial inventory states, and truck travel-time matrices.

## Zones

|                                | Zone 1 | Zone 2 |
| ------------------------------ | ------ | ------ |
| Number of stations             | 25     | 39     |
| Number of rebalancing vehicles | 2      | 3      |

The two zones differ in network size and demand pattern. Unless otherwise specified, all other parameters are shared across the two zones.

## Vehicles and Depot

| Parameter                               | Value                                    |
| --------------------------------------- | ---------------------------------------- |
| Vehicle capacity, `c^v`                 | 25 bikes                                 |
| Depot                                   | Node `0` in the truck travel-time matrix |
| Loading/unloading time per station stop | 10 minutes                               |

## Stations

| Parameter                             | Value                                                   |
| ------------------------------------- | ------------------------------------------------------- |
| Station capacity, focal platform      | 40 bikes at each station                                |
| Station capacity, competitor platform | 40 bikes at each station                                |

## User-Choice Model

| Parameter | Value | Meaning                                                   |
| --------- | ----- | --------------------------------------------------------- |
| `omega1`  | 0.25  | Share of focal-platform members                           |
| `omega2`  | 0.25  | Share of rival-platform members                           |
| `omega3`  | 0.50  | Share of casual users                                     |
| `alpha`   | 0.10  | Preference adjustment factor for using the other platform |
| `zeta`    | 0.80  | Substitution conversion factor for cross-platform usage   |

## Cost and Revenue

| Parameter              | Value                    |
| ---------------------- | ------------------------ |
| Unit truck travel cost | 0.4 CNY per minute       |
| Unit trip revenue      | 2 CNY per satisfied trip |

## Time Settings

| Parameter                   | Value                                              |
| --------------------------- | -------------------------------------------------- |
| Rebalancing window          | 14:00--20:00                                       |
| Demand time step            | 5 minutes                                          |
| Released demand intervals   | `clock` from 14:00 to 21:55, covering 14:00--22:00 |
| Decision time step, `tau^d` | 10 minutes                                         |
| Rolling horizon, `T^R`      | 1 hour                                             |
| Planning horizon, `T^P`     | 2 hours                                            |
| Forecasting horizon, `T^F`  | 6 hours                                            |
