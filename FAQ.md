## Where do I find today's and tomorrow's prices?

In Strømligning v1.4.0 or later, open the integration options and enable **Add daily prices in Nord Pool format**. Enable **Include price forecasts for the next week** if you want an estimate for tomorrow before the published prices arrive.

In **Developer tools → States**, find `sensor.stromligning_daily_prices` (including VAT). The exact entity ID can differ in your installation. For prices excluding VAT, enable the `daily_prices_ex_vat` entity in the integration's entity list.

| Data | Attribute |
| --- | --- |
| Today's prices | `today` for values, `raw_today` for timestamped periods |
| Tomorrow's prices or forecast | `tomorrow` for values, `raw_tomorrow` for timestamped periods |
| A full day of published prices has been fetched | `tomorrow_valid` |
| Tomorrow's data includes a forecast | `forecast_data` |

Each raw period contains `start`, `end`, and `value` in DKK/kWh. The periods follow the configured resolution (hourly or 15 minutes). The sensor's state is the current price.

## What changes when tomorrow's prices are published?

| What Strømligning has fetched | `raw_tomorrow` and `tomorrow` | `tomorrow_valid` | `forecast_data` |
| --- | --- | --- | --- |
| No published prices or usable forecast | Empty | `false` | `false` |
| A forecast, with forecasts enabled | Forecast data | `false` | `true` |
| A complete day of published prices | Published prices | `true` | `false` |

The lists switch to published prices after the integration fetches a complete day. If you're waiting for an update, look for the **Next data refresh** entity. For automations that require published prices, check `tomorrow_valid` before using tomorrow's list.

## Can I use the existing sensors?

Yes. Today's prices are in the `prices` attribute of `sensor.stromligning_current_price_vat`. Tomorrow's prices are in the `prices` attribute of `binary_sensor.stromligning_tomorrow_available_vat`. That binary sensor can be `off` and still contain a forecast. Check `forecast_data` for the forecast and use the `on` state to check for a complete day of published prices. Each period in these `prices` attributes uses `price` for the value.

The separate `forecasts_vat` and `forecasts_spotprice_vat` sensors cover periods starting the day after tomorrow.

## How do I show the forecast on my dashboard?

The ApexCharts example shows today's prices and uses a separate colour for tomorrow's forecast until the published prices arrive. See [Displaying prices in Apexchart card](Displaying-prices-in-Apexchart-card#today-and-tomorrow-with-forecast).
