# Uber Ride Streaming Demo

A FastAPI demo that generates synthetic ride records and publishes them as JSON events to Azure Event Hubs. Open `/` for the demo homepage or visit `/book` to generate and publish a ride, then view its summary and delivery status.

Configure `CONNECTION_STRING` and `EVENT_HUBNAME` in `.env`, then run:

```bash
pip install -r requirements.txt
uvicorn api:app --reload
```

## Project screenshots

The images below show the supporting ingestion, storage, and Event Hubs setup.

![Azure Data Factory ingestion pipeline](public/adf.png)

![Azure Blob Storage container with ride and mapping data](public/blob.png)

![Azure Event Hubs namespace metrics](public/eventhub.png)

![Events](public/events.png)

![Website Home Page](public/website-homepage.png)

![Website Booking Details Page](public/website-bookpage.png)

![Databricks: Rides Ingestion Pipeline](public/rides-ingestion.png)

![Medallion Architecture](public/medallion.png)