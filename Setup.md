## How To Setup:
For installing node module from this repo it can be done by following command:

    npm install -g git+https://git@github.com/brain64bit/codem-transcode.git#db-port-config

If you're using postgresql dont forget to install pg driver:

    npm install -g pg

Prepare json file configuration for used by **codem-transcode**, for example:

    {
      "port":            8080,
      "access_log":      "log/transcode.log",
      "database":{
        "dialect": "postgres",
        "username": "database_user",
        "password": "database_password",
        "database": "database_name",
        "host": "database_host",
        "pool": 5,
        "port": 5432
      },
      "slots":           8,
      "interface":       "127.0.0.1",
      "encoder":         "ffmpeg",
      "scratch_dir":     "/tmp",
      "use_scratch_dir": true,
      "ffprobe":         null
    }

Based on this configuration, its required to install **pg** node module. After that you can start run the codem-transcode:

    codem-transcode -c config.json

For the first time it will run several migrations, as you can see:

    Executing migration: 20130305100924-create-jobs.js
    Executed migration: 20130305100924-create-jobs.js
    Executing migration: 20130702120654-add-thumbnails-to-jobs.js
    Executed migration: 20130702120654-add-thumbnails-to-jobs.js
    Executing migration: 20140822085031-add-playlist-and-segments-to-jobs.js
    Executed migration: 20140822085031-add-playlist-and-segments-to-jobs.js
    Executed migration: 20140822085031-add-playlist-and-segments-to-jobs.js
    23 Apr 00:15:31 - Started server on interface 127.0.0.1 port 8080 with pid 2784.

## Troubleshoting

If you got exception: 
```Could not write job 15993d59057a8cfeec1bdf2b79f0d3e46e9fa9ac to the database.``` 
please recreate your database (current workaround), see [#3247](https://github.com/sequelize/sequelize/issues/3247)