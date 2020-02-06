Welcome to the smartHomeDevicesForDisabled wiki!

**Get Started - Developers**
I utilized Flask, Gunicorn, and Nginx. Thus said, I had to change the __init__.py to point to the configuration file in production and recreate the database by uncommenting dev_db() in __init__.py, activate env, run python3 wsgi.py, then uncommenting dev_db() again before restarting the gunicorn service. Obviously, there should be a better way, and the database should not need re-creating each time (we would lose data). I'm going to make an issue for that. 