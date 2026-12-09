## Where are today's and tomorrow's prices?

In **Developer tools → States**, look for these entities. Entity IDs can differ between installations.

| Data | Entity | Attribute |
| --- | --- | --- |
| Today's prices incl. VAT | `sensor.stromligning_current_price_vat` | `prices` |
| Tomorrow's prices incl. VAT | `binary_sensor.stromligning_tomorrow_available_vat` | `prices` |

Each period has a `start`, an `end`, and a `price` in DKK/kWh.

## How do I tell forecast and published prices apart?

Enable **Include price forecasts for the next week** in the integration options to see tomorrow's forecast when available.

| Tomorrow sensor | `forecast_data` | `prices` |
| --- | --- | --- |
| `off` | `false` | Empty |
| `off` | `true` | Forecast data |
| `on` | `false` | A full day of published prices |

The same `prices` attribute updates once the integration has fetched the published prices. Use the `on` state if your automation requires published prices. The separate `forecasts_vat` and `forecasts_spotprice_vat` sensors start the day after tomorrow.

[Show published prices and the forecast in ApexCharts](Displaying-prices-in-Apexchart-card#today-and-tomorrow-with-forecast)
