# MSc-AAI---FAI-Course-Work
Academic Coursework Project – Explainable Hybrid Route Optimisation and Resource Allocation for Last Mile Delivery  This project develops an explainable hybrid AI system for last mile delivery, combining machine learning, A* search, and a rule based knowledge system to improve route planning and vehicle allocation.

## Folders

| Folder | What's in it |
| **`Data/`** | The dataset. `Data/Sample/` is the raw 237 route LMRRC sample plus the vehicle fleet knowledge base: `Data/Clean/` is the cleaned data and EDA chart produced by notebook 01. |
| **`notebooks/`** | The pipeline notebooks |
| **`outputs/`** | The saved route/vehicle plan (JSON), written automatically when notebook 04 is run. |
| **`models/`** | The trained regression model (`route_cost_best_model.joblib`) and its comparison metrics, produced by notebook 02. |

## What notebooks 01, 02 and 03 do

- **`01_Data_Cleaning.ipynb`** — cleans the raw 237 route sample (checks for missing zone
  IDs, duplicate coordinates, implausible speeds, etc.) and produces the exploratory charts. Saves
  its output to `Data/Clean/`.

- **`02_Model_Training.ipynb`** — trains a Decision Tree and a Random Forest to predict real
  travel time between stops, tested on both a chronological split and
  spatial hold-out. Saves the winning model to `models/`.

- **`03_Route_Planner.ipynb`** — **the one to run.** Lets you type in (or CSV load)
  a depot and stops, predicts the travel time for the route using the saved model, and recommends
  a vehicle.  It's self contained it loads the already trained model and fleet data by itself.
  **notebooks 01 and 02 don't need to be run first.**

## Running it

Just open `notebooks/03_Route_Planner.ipynb` and run all cells top to bottom.
Everything it needs is already saved in this repo. Notebooks 01 and 02 only need re running if needed
