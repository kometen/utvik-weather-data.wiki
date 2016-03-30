Welcome to the utvik-weather-data wiki!

crontab entry

sed "s/arrowXY/$(arrow $(/usr/local/bin/psql -d weather -Aqt -F , -c 'select wind_direction from readings order by date desc limit 1'))/" compass-wheel-arrow-template.svg > wind-direction.svg
