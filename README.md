# Europe Weather Forecast

A simple static weather forecast application for European cities using the free 7Timer API. The project displays a 7-day forecast without requiring API keys, accounts, or a backend server.

## Features

- 7-day weather forecast for major European cities
- No API key required; uses the free 7Timer API
- Responsive design for desktop and mobile screens
- Fast, lightweight HTML/CSS/JavaScript implementation
- City selector for Paris, Berlin, Rome, Madrid, and London
- Live forecast data loaded from the 7Timer API

## Supported Cities

- Paris, France
- Berlin, Germany
- Rome, Italy
- Madrid, Spain
- London, UK

## Technologies Used

- **HTML5** - structure and content
- **CSS3** - styling, layout, and responsive design
- **JavaScript (ES6+)** - UI logic and API integration
- **7Timer API** - weather forecast data source

## How It Works

1. Select a city from the available options.
2. The app fetches weather data from the 7Timer API using the city's coordinates.
3. The forecast is displayed for the next 7 days with temperature, weather conditions, and wind speed.

## API Information

This project uses the [7Timer API](https://www.7timer.info/), a free numerical weather prediction service that does not require registration or API keys.

API endpoint:

```text
https://www.7timer.info/bin/api.pl?lon={longitude}&lat={latitude}&product=civil&output=json
```

## Deployment

This project can be hosted with GitHub Pages:

1. Open the repository settings.
2. Navigate to the Pages section.
3. Select the main branch as the source.
4. Publish the site at `https://{username}.github.io/{repository-name}`.

## Local Development

Open `index.html` in a web browser. No build process or server is required.

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)

## Project Status

This is a small learning project focused on static frontend development and API consumption from browser JavaScript.

## License

No license file has been added yet.
