# Modeling Vertical Heat Transport in Icy Moons

MIT Department of Earth, Atmospheric and Planetary Sciences | Undergraduate Thesis, 2024–2025

Faculty Supervisor: Christopher Hill

## Scientific Background

Icy moons such as Europa and Enceladus contain liquid-water oceans beneath their ice shells, making them promising environments in the search for extraterrestrial life. Tidal heating caused by gravitational interactions helps prevent these oceans from freezing completely.

Understanding the relative proportions of ice and liquid water is important for assessing the long-term habitability of these moons. Ice-shell thickness also affects heat loss and the exchange of material between the ocean and the surface.

Both depend on the balance between internal heating and surface cooling. We can use simple numerical models to investigate how the different thermal properties of ice and liquid water affect this balance.

## My Contributions

I independently developed a one-dimensional numerical model in Python to investigate vertical heat transport in an ice–ocean system. I divided the ocean column into vertical layers and used Fourier's law to calculate heat flow between adjacent layers. Then I used the forward-Euler method to update the temperature of each layer over time.

I tested the model against a known analytical solution and checked the conditions for numerical stability. I then extended the model to investigate how differences in thermal conductivity between ice and liquid water affect the temperature distribution.

## Key Findings

Even with a warm lower boundary, heat transport in the deeper layers was limited by small temperature differences between adjacent layers. When I accounted for the higher thermal conductivity of ice, the upper layers cooled more because heat could escape more readily.

Four of the ten layers remained below freezing in both simulations, suggesting that the difference in thermal conductivity affected the temperature distribution but did not change the estimated ice fraction in this particular model.

**Undergraduate Thesis:** [Modeling Non-Rotational Ocean Circulation and Heat Distribution in Icy Moons](https://dspace.mit.edu/entities/publication/09c248eb-7cff-4cf1-b69a-d261337161ff) (MIT, 2025)

## Data Availability

The model does not require external datasets. All model parameters and initial conditions are defined in the notebook.

See the [notebook](icy_moon_heat_transport.ipynb) for a detailed walkthrough of my research. The interactive notebook can be run to explore different initial temperature profiles and model parameters.
