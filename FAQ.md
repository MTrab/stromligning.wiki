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

## Can I use Strømligning with EV Smart Charging or EV Planner?

In Strømligning v1.4.0 or later, enable **Add daily prices in Nord Pool format**. In [EV Smart Charging](https://github.com/jonasbkarlsson/ev_smart_charging#configuration) or [EV Planner](https://github.com/Dinnsen/ha-ev-planner#get-started), select `sensor.stromligning_daily_prices` as the price entity. Both read `raw_today` and `raw_tomorrow` from that sensor.

You can also combine the two standard Strømligning entities in a template sensor. Add this to `configuration.yaml`. If you already have a `template:` section, add the sensor there. Adjust the entity IDs if needed, reload the template entities, and select `sensor.ev_prices_combined` as the price entity.

```yaml
template:
  - sensor:
      - name: EV prices combined
        unique_id: stromligning_ev_prices_combined
        unit_of_measurement: DKK/kWh
        availability: "{{ has_value('sensor.stromligning_current_price_vat') }}"
        state: "{{ states('sensor.stromligning_current_price_vat') }}"
        attributes:
          prices: >
            {% set today = state_attr('sensor.stromligning_current_price_vat', 'prices') or [] %}
            {% set tomorrow = state_attr('binary_sensor.stromligning_tomorrow_available_vat', 'prices') or [] %}
            {% set result = namespace(periods=[]) %}
            {% for period in today + tomorrow %}
              {% set result.periods = result.periods + [{
                'start': as_datetime(period.start).isoformat(),
                'end': as_datetime(period.end).isoformat(),
                'price': period.price
              }] %}
            {% endfor %}
            {{ result.periods }}
```

[Smart EV Charging by twarberg](https://github.com/twarberg/ev-smart-charging#str%C3%B8mligning-today--tomorrow-joiner) also accepts the template sensor. Set the attribute to `prices` and the fields to `start`, `end`, and `price`. It reads one list, so if you use the Nord Pool-format sensor as the source for this template, read `raw_today` and `raw_tomorrow` from that sensor and use `period.value` in place of `period.price`.

With forecasts enabled in Strømligning, both setups can supply estimated prices for tomorrow before the published prices arrive. If you want charging to use published prices only, turn forecasts off in Strømligning.
