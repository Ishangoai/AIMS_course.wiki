### Vincent, please update since the below is outdated


MLflow
Set the api key in your environment by creating this file

$ echo -e "url: https://cds.climate.copernicus.eu/api\nkey: {CDS_API_KEY}" > ~/.cdsapirc

Then run the app by:

$dagster dev

In a separate terminal run:

$ mlflow ui --backend-store-uri sqlite:///mlflow_local_tracking.db

Then click navigate to the ui links.
