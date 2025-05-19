MLflow
Set the api key in your environment by creating this file

$ echo -e "url: https://cds.climate.copernicus.eu/api\nkey: {CDS_API_KEY}" > ~/.cdsapirc

Then run the app by:

$dagster dev

In a separate terminal run:

$ mlflow ui

Then click navigate to the ui links.
