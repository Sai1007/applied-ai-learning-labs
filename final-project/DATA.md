# California Housing data

`california_housing.csv` is the real dataset returned by
`sklearn.datasets.fetch_california_housing(as_frame=True)`. It contains 20,640
historical census block groups, eight numerical input columns and the numerical
`MedHouseVal` target. The source and CSV SHA-256 are recorded in the saved data
quality JSON files.

Official documentation:
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html

The target uses $100,000 units. The models use those units internally; displays
and price errors convert once to dollars. `MedInc` remains in dataset income
units in the shared fact sheets. Rooms, bedrooms and occupancy are averages,
not the features of a specific property. The dataset includes an upper cap on
the recorded target. These data do not establish current market values.

The bundled CSV allows offline demonstrations. If it is missing, the loader
fetches it through the official scikit-learn function. No synthetic records or
invented outcomes are used for the reported evaluation.
