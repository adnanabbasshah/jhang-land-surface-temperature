# Land surface temperature in Jhang, 2000 to 2024

How warm the ground is by day and by night in Jhang District, Pakistan, month by month, and whether it is changing.

![Trend of day and night land surface temperature for each month](images/jhang_lst_trends.png)

Red is day, blue is night. Where the trend passes the Mann-Kendall test, the panel says so.

## How to make one

1. **Build a table.** For every month since 2000, write the average day and night temperature of the ground in the district.
2. **Look at one month at a time.** January is compared only with other Januaries, so the seasons do not hide the change.
3. **Test the trend.** The Mann-Kendall test asks if the values really rise or fall over the years, or only jump around.
4. **Draw twelve small panels.** All of them share the same scale, so the eye can compare January with June.
5. **Name only the real trends.** A panel gets a label only when the test finds a trend.

**Tools:** Python, with pandas, matplotlib and a Mann-Kendall test

## Keep in mind

This is the temperature of the ground, not of the air. On a sunny day the two can be far apart.

---

The code and the data files are not public. For questions, [write to me through my portfolio](https://adnanabbasshah.netlify.app).

By Adnan Abbas Shah · [Portfolio](https://adnanabbasshah.netlify.app) · [Research site](https://adnanabbasshah.github.io) · [More maps and films](https://github.com/adnanabbasshah/visualizations)
