# DineSmart

A hackathon prototype (CodeFest) that recommends nearby restaurants to hotel guests. Built with a teammate, [notjameskang](https://github.com/notjameskang).

> **Status: prototype.** It is not connected to any hotel company or hotel API. `restaurants.csv` is made-up sample data.

## What's here

- `DineSmart/` is the front end (React + Vite): a short preference survey and a results view.
- `DineSmart/dinesmart/questionnare/codefest.py` is a small Flask app that looks up restaurants with the Google Places API.
- `restaurants.csv` is fake sample data (names, addresses and ratings are invented).

## Running it

The Flask app needs a Google Places API key. Keep the key in an environment variable or an untracked file; never commit it. See the source for the variable it expects. There is no hosted demo.

## Not built

Hotel-brand integrations, ranking beyond the survey filters, tests and deployment.

## Contributing

It is a finished hackathon project and not actively maintained. Issues and forks are welcome.

## License

MIT, see [LICENSE](LICENSE).
