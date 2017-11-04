# Spark

The Maja-web framework is based on **[Spark](http://sparkjava.com)**.

With Maja-web you can write an **Action** for every route. The HTML page has the same file name as the class. You can use the ActionBase class for pageless actions.

# Templates

Maja uses the very simple template engine **Apache Velocity**. In the Action class execute() method you can add data to the template engine using the put() method. With $T.esc("...") you can escape text within the HTML file.

Maja uses Bootstrap (and often the "SB Admin 2" theme) for making nice web apps.

# Logging

Maja uses **Tinylog** for simple logging to the console.

*Why to the console? Logging to the console is good if the webapp runs in a Docker container. With Docker you can easily access the log output and you can limit the log size (e.g. max-size=1m, max-file=3).*

The default log level is warning. You can set the log level using the env var "LOGLEVEL" (uppercase!) with the values DEBUG, INFO, ERROR, OFF and TRACE.

# Application configuration

Maja-web uses the **AppConfig.properties** file for configuration. If it cannot access "AppConfig.properties" (development!) it tries "/AppConfig.properties" (production in Docker container!). The file "/AppConfig.properties" within the Docker container is usually mapped to a file on the host. The config is usually used for database and auth. You can access the config using the **"config"** variable of type **AppConfig** within AbstractWebApp.