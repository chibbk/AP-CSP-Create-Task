<p align="center">
  <img src="images/banner.svg" alt="AP CSP Create Task: a vehicle value estimator in Python. Shooting stars light up a path through a tree of vehicle types to its price, first for an SUV and then for a sport-bike." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&amp;logo=python&amp;logoColor=9fd8ff" alt="Python">
</p>

This is the Create Performance Task I submitted for my 2023 AP Computer Science Principles test.

It models a car dealership that is developing a website to estimate the value of the vehicle a user hands in. The dealership buys SUVs, sedans, sports cars and motorcycles. The car types are kept in a list, so it can easily add or remove one.

<p align="center">
  <img src="images/streak.svg" alt="" width="100%">
</p>

## How a vehicle is valued

| Vehicle | Base value | Bonus |
| --- | --- | --- |
| SUV | $20,000 | +10% if the model is after 2017 |
| Sedan or sports car | $15,000 | |
| Motorcycle | $8,000 | |
| Sport-bike | $8,000 | +20% if the model is 2020 or after |

The vehicle then loses part of that value:

- **More than 100,000 miles:** −20%
- **Uninsured:** −10%
- **Has been in an accident:** −10%

For example, a 2019 SUV starts at $20,000 and gets the 10% bonus, which makes $22,000. If it has 120,000 miles, is insured and has never been in an accident, it loses 20% and is valued at $17,600. The banner above follows the same steps.

## Running the code

```bash
python apcsp.py
```

[apcsp.py](apcsp.py) asks a few questions about the vehicle, then prints its value.

The AP CSP task must contain at least 1 user-defined function and 1 array. Here, the functions are `find_vehicle` and `vDamages`, and the arrays are `cars` and `bikes`.

<p align="center">
  <img src="images/meteor-shower.svg" alt="Shooting stars fall towards the horizon and burn up in a thin blue atmosphere" width="100%">
</p>
