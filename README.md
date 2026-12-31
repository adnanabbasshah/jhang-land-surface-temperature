# Land surface temperature in Jhang, 2000 to 2024

How warm the ground is by day and by night in Jhang District, Pakistan, month by month, and whether it is changing.

![Trend of day and night land surface temperature for each month](images/jhang_lst_trends.png)

Red is day, blue is night. Where the trend passes the Mann-Kendall test, the panel says so.

## How it works

[`lst_trends.py`](lst_trends.py) holds functions that:

- test each month for a trend with Mann-Kendall (`analyze_trends`)
- draw the twelve panels above (`create_trend_plots`)
- draw a year by year polar animation (`generate_matplotlib_animation`)

## Run it

```bash
pip install -r requirements.txt
```

```python
import pandas as pd
from lst_trends import create_trend_plots

df = pd.read_csv("your_lst.csv")
create_trend_plots(df)
```

The table needs four columns: `year`, `month`, `Day_LST` and `Night_LST`, with temperatures in °C.

---

By Adnan Abbas Shah · [Portfolio](https://adnanabbasshah.netlify.app) · [Research site](https://adnanabbasshah.github.io) · [More maps and films](https://github.com/adnanabbasshah/visualizations)
