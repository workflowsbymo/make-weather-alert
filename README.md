# Make.com Weather Alert

A daily weather alert built in Make.com.

Every morning at 6 AM (Africa/Lagos):

1. OpenWeatherMap "Get current weather" pulls the current weather for Lagos, NG.
2. An if-else router checks the temperature.
3. Temperature 20 C or below: a Gmail "Cold weather alert" email is sent.
4. Anything warmer (Else route): a Gmail "Today's weather" email is sent.
5. Both emails include the live temperature.

## Screenshots

- `make-weather-alert-workflow.png`: full scenario view with the test run.
- `make-weather-alert-canvas.png`: the flow only.
- `gmail-weather-email.png`: the test email received in Gmail.

## First test

- Temperature: 24.86 C in Lagos.
- Else route fired, email delivered in about one second.
- Run used 2 operations and 2 credits.

## Notes

- API keys and connection details are stored in Make, not in this repo.
