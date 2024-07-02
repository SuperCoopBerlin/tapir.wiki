There are 3 ways to investigate errors happening on the production server.

# Read the logs directly
If you have access to the production server, you can ssh to it then run `docker logs tapir-tapir-1`. You should see the latest errors.

You can also check the scheduled tasks with `docker logs tapir-celery-1` for example. Run `docker ps` to get a list of running containers. This method also works on the test server. 