# times_hourly

A synthetic TIMES model of a power system at half-hourly resolution over a full year: 17,520 timeslices. It shows
how the time to build a TIMES model grows with the number of timeslices, and where TIMES in GAMS spends that time.

Licence: CC BY 4.0 (`LICENSE`).

## Attribution

times_hourly, (c) 2026 Amit Kanudia, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

## The model

Two fictional regions, `R1` and `R2`, over five periods (2025, 2030, 2035, 2040, 2050). In each region:

- electricity balanced in every half-hour at five points: the grid (`ELCC`), a wind and a solar collector (`ELCW`,
  `ELCS`), distribution (`ELCD`) and final demand (`DEMELC`);
- about a hundred plants, storage units and links feeding them: gas, coal, oil, biomass and nuclear plants of
  several vintages and efficiencies, hydro, wind and solar, batteries and pumped hydro;
- new gas, biomass, nuclear, wind, offshore wind, solar and batteries to invest in;
- fuels (`NGA`, `COA`, `OIL`, `BIO`, `URN`) and `CO2` balanced over the year;
- availability of wind and solar in every half-hour, of hydro by month; demand by half-hour.

Every number in it is made up: costs are round stylized values, and the demand, wind and solar profiles are
formulas with seeded noise. It describes no real system.

Timeslices: `ANNUAL`, 12 months (`M01` ... `M12`, the `SEASON` level), the days of each month (`M01D01`, `WEEKLY`)
and 48 half-hours of each day (`M01D01H0000`, `M01D01H0030`, ... `DAYNITE`).

## The case folder

`halfhourly/` holds the run file and the DD files it reads:

| File | What it holds |
|---|---|
| `halfhourly.run` | the run file |
| `halfhourly_ts.dd` | the timeslices |
| `base.dd` | regions, commodities, processes and their data |
| `syssettings.dd` | periods, discounting, the timeslice tree and year fractions |
| `demand.dd` | the half-hourly shape of demand (`COM_FR`) |
| `profiles_r1.dd`, `profiles_r2.dd` | availability of wind and solar by half-hour, hydro by month (`NCAP_AF`) |
| `cplex.opt` | CPLEX options |

**Attributes and tables**: `COM_TSL` and `PRC_TSL` at `DAYNITE`, `TS_GROUP`, `TS_MAP`, `G_YRFR`, `COM_FR`,
`COM_PROJ`, `NCAP_AF`, `NCAP_AFC`, `STG_EFF`, `ACT_EFF`, `NCAP_PASTI`, `NCAP_COST`, `NCAP_FOM`, `NCAP_TLIFE`,
`NCAP_START`, `NCAP_BND`, `ACT_BND`, `ACT_COST`, `PRC_VINT`, `VDA_EMCB`.

**What to look at**: the time to the matrix, and in TIMES in GAMS the generation of the commodity balances
(`EQG_COMBAL`) in GAMS's profile (`OPTION PROFILE=1`, in the listing).

**Solves with**: TIMES v4.9.8 in GAMS 54.1.0, CPLEX.

## Case

| Case | Regions | Timeslices | Rows | Columns | Non-zeros | TIMES in GAMS, to the matrix | TIMES-OS, to the matrix | Command |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| halfhourly | 2 | 17,520 | | | | | | `python TIMES.py run times_hourly/halfhourly` |
