The transcoder responds to a couple of UNIX signals:

* SIGINT/SIGTERM: Shut down the server (will kill all ffmpeg child processes);
* SIGUSR1: Close log files and reopen them.