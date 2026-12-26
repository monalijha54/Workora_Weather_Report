# Weather Report

A command-line program that looks up any city with the free Open-Meteo API and prints the temperature, the chance of rain and the wind, with a plain message for every error.

**Built for:** Workora Python Development, Task 4 (Weather Report from a Public API)

![The tool running in a terminal](screenshot.png)

## What it does

- Finds the city with the geocoding API, and narrows it with a country: "Leh, India"
- Fetches the weather now and today's forecast for that place, in its own time zone
- Prints temperature, chance of rain and wind speed in a readable report
- A plain message for an unknown city, no internet, a slow answer or a refused request
- Works offline with saved answers (--saved data/saved), which is also how it is tested
- Needs no API key, so there is no secret to leak

## Run it

1. Install Python 3.10 or newer.
2. Make a virtual environment and install requests: `pip install -r requirements.txt`.
3. Get the weather: `python weather.py Pune` (or `python weather.py "Leh, India"`).
4. Without the internet: `python weather.py Pune --saved data/saved`.
5. Run the checks: `python check.py`.

## How I checked it

- `python check.py` passes all 15 checks.
- By hand, I ran `python weather.py Pune` live and compared it with the saved run (`python weather.py Pune --saved data/saved`). I also checked that `Leh` finds Le Havre in France while `"Leh, India"` finds Leh in Ladakh, and that a misspelt city, an empty city name, no internet and a 0.001 s timeout each print a plain one-line message and exit with code 1.

## Sample output

```
Weather for Pune, Maharashtra, India
  Now, 12:45      30.0 °C, overcast
  Humidity        36%
  Wind now        1.8 km/h
  Today, 26 Dec   18.7 °C to 31.1 °C, overcast
  Chance of rain  2%
  Wind up to      15.2 km/h
Weather data by Open-Meteo.com
```

## Errors it handles

- Unknown city: `Sorry: No place called 'Pnue' was found. Check the spelling, or add the country: Pune, India.` (exit code 1)
- No internet: `Sorry: Could not reach the weather service. Check your internet connection and try again.` (exit code 1)
- Slow answer (more than 10 seconds): `Sorry: The weather service did not answer within 10 seconds. Check your internet connection or try again later.` (exit code 1)
- Empty city name: `Sorry: Please type a city name.` (exit code 1)
- A refused request or another failed status shows the service's own reason, or the status code, after `Sorry:`; an answer that is not JSON is reported as not JSON.

![Plain error messages in a terminal](screenshot-errors.png)

## Data

Weather data by [Open-Meteo.com](https://open-meteo.com/), under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence. The API is free for non-commercial use and needs no key.

## What this project taught me

I learned how two API calls fit together: the geocoding answer gives a place's coordinates, and those coordinates fetch the forecast, with every request going through one `get_json()` helper that has a timeout and turns failures into plain messages. The tricky parts were the order of the `except` blocks (a `ConnectTimeout` is both a timeout and a connection error), catching a body that is not JSON, and reading units from the answer so the report still works for Fahrenheit or a missing value. Next I would add the `--days` table for the next three days and an `--imperial` option for Fahrenheit and miles per hour.
