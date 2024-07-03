There are 3 ways to investigate errors happening on the production server.

# Read the logs directly
If you have access to the production server, you can ssh to it then run `docker logs tapir-tapir-1`. You should see the latest errors.

You can also check the scheduled tasks with `docker logs tapir-celery-1` for example. Run `docker ps` to get a list of running containers. This method also works on the test server. 

# Get email notifications
Django can send emails automatically when an error happens on the server. The email contains the stacktrace and informations about the request that triggered the error, like which user was logged in, which headers were sent...

If you want to receive these emails, you need to add your email to `prod1.supercoop.de/tapir/docker-compose.yml` on the [Infrastructure repo](https://github.com/SuperCoopBerlin/infrastructure/blob/56a2fccbf8248aca923d90053e1aa7e077f0d510/prod1.supercoop.de/tapir/docker-compose.yml), under `services/tapir/environment/DJANGO_ADMINS`. If you don't have access to the Infrastructure repo, ask in the #tapir or #it_team channels on Slack for someone that has access to add your email to the file. 

Email notifications are only sent from the production server. The test server does not send emails.

# Get Slack notifications.
Similarly to email notifications, we also send messages to Slack when errors happen on the production server. Join the #tapir-server-errors channel to receive the notifications.

Slack messages are sent through the [SendExceptionsToSlackMiddleware](https://github.com/SuperCoopBerlin/tapir/blob/027c1c6baa06b5d8ac14ebba26e0f1bdc2e014ee/tapir/core/middleware.py#L11)

Slack messages are only sent from the production server. The test server does not send messages.