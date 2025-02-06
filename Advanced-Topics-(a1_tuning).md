# Adjust the charging rate on a charging event
* Config option: `charge_rate_multiplier`
* Default: 1.1

When Batcontrol reaches the lowest point in the price curve, it determines which future hours exceed a minimum price threshold. For those hours, it retrieves the required Wh from the load profile, and those Wh are then recharged.

```
charge_rate = required_recharge_energy/remaining_time
charge_rate * charge_rate_multiplier = final_charge_rate
if final_charge_rate < 500W  then charge_rate = 500W 
```

Example:

We are currently at a price of €0.30. We plan to recharge for two hours during which the price will exceed €0.35, and we will need 600 Wh and 400 Wh respectively. The battery is empty, so we recharge a total of 1,000 Wh. Because there are conversion losses, we use the charge_rate_multiplier to increase the charging power:

```1,000 Wh * 1.1 = 1,100 W```

With a multiplier value of 1.0, you may observe that the charging power ramps up over the course of the hour because the setpoints are reached too slowly. At a value of 1.5, the target is reached more quickly and then charging slows steadily as the hour progresses.

![Example pic for different charge_rate_multiplier](https://villain.bitcave.cc/~strubel/batcontrol/charge_rate_multiplier.png)

# Adjust Charging pricepoint
* Config options:
  * `soften_price_difference_on_charging` ; true / false  - Enable / Disable
  * `soften_price_difference_on_charging_factor` ; 
* Default: disabled


# Granularity in price calculations:
* Config option: `round_price_digits`
* Default: 4