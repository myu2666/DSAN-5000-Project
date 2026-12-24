# DSAN-5000-Project

## Project repository 

Instructions for how to run the project:
* All of the code and documentation for the project can be found in the `project/technical-details` repository.
* Within `technical-details`, the .ipynb files in each folder are empty aside for a link to `main.qmd` in the repository. All of the code and writing for the project is contained within each `main.qmd`.
* For `data-collection`, an OldCarsData API Key is necessary to run the queries within the `main.qmd`. 
  * The API key should be stored in an environment variable or configuration file as required by the project code.
  * As the code is set up right now, an API key tied to a free account will not work for data collection. Any of the paid plans must be used to successfully run the queries as the project is run right now, but this can be changed by reducing the number elements in the enthusiast car list to 10 or less, as the free plan only allows for a 10 queries per month. The paid plans are on the pricier side ($49 for the basic plan), but it is what was necessary for the project.
  * Ensure that the API key is correctly configured before attempting to run any data collection queries to avoid errors.
* Any and all python packages are listed in the python code cells within the `main.qmd` files.