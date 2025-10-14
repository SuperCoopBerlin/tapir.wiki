Welcome to the Tapir wiki!

Here I ([Théo](https://github.com/Theophile-Madet)) will try to define what our needs are in terms of documentation and propose an outline of the documentation's structure to serve as a discussion base. Once the team agrees on a place, format and process, the intention is for the documentation effort to be distributed among the team.

# Goals

The goals are to :
* enable current developers to do more 
* facilate the welcoming of new members 
* ensure the maintainability of Tapir through time and changes within the team

In order to work toward those goals, we intend to document how to develop, test, and deploy Tapir.

Linked with the documentation on Tapir development are two other user groups : data analysis and member office. Ideally, we would find a way to avoid repeated work and inconsistencies between these documentations. However, in order to help the current dev team members faster, I suggest that we work toward that goal in a second step.

An overview of previous documentation efforts is available on [this page](https://github.com/SuperCoopBerlin/tapir/wiki/Already-existing-documentation).

# Outline proposal

Following our meeting on the 05.06.24 ([notes](https://wiki.supercoop.de/wiki/IT_bi-weekly_minutes#05.06.24)), I suggest to start with the following content: 
* Release process: how do we go from a feature request or a bug report to a new version being deployed to the production server?
  * Original draft proposal: https://etherpad.wikimedia.org/p/supercoop-tapir-release
  * Formalized page: https://github.com/SuperCoopBerlin/tapir/wiki/Feature-development-process-and-tracking
* Automated tests:
  * When and how to write tests
  * What kinds of tests do we use
  * How to run them and read the results
  * What is test coverage and how to check it
* Debugging:
  * [Investigate errors on the production server](https://github.com/SuperCoopBerlin/tapir/wiki/Debugging-%E2%80%90-Investigate-errors-on-the-production-server)
  * [Using a debugger](https://github.com/SuperCoopBerlin/tapir/wiki/Debugging-%E2%80%90-using-a-debugger)
* Getting started:
  * [Resources to get started with Python and Django](https://github.com/SuperCoopBerlin/tapir/wiki/Where-to-learn-Python-and-Django)
  * [How to setup your development environment](https://github.com/SuperCoopBerlin/tapir/wiki/Setting-up-you-development-environment):
    * How to get Tapir running on your local machine
    * Setup your IDE
  * Learn by example: walking through the most common used features to understand how they are setup
    * Examples:
      * [How to add a page](https://github.com/SuperCoopBerlin/tapir/wiki/How-to-add-a-page): URLs, Views, templates
      * [How are members created](https://github.com/SuperCoopBerlin/tapir/wiki/Member-creation-process): Models, forms, permissions, validation
      * Shifts:
        * [Overview](https://github.com/SuperCoopBerlin/tapir/wiki/Shifts-%E2%80%90-Overview): vocabulary, which models and views are used, score
        * [Structure](https://github.com/SuperCoopBerlin/tapir/wiki/Shifts-%E2%80%90-Structure): what goes in which class
        * Automated tests: [overview](https://github.com/SuperCoopBerlin/tapir/wiki/Automated-tests-%E2%80%90-overview) and [examples](https://github.com/SuperCoopBerlin/tapir/wiki/Automated-tests:-examples-within-the-shifts-app).
    * Points that we should make sure are described in the examples:
      * Working with database models and migrations
      * Access permissions
      * Writing and testing services
* Misc points to address:
  * LDAP
  * Scheduled tasks with Celery
  * Sending emails
  * Keeping track of changes with LogEntry models
  * Translations
  * Deployment (meeting on the 25.06.24: https://supercoopberlin.slack.com/archives/CHNUD32JJ/p1717685190055969)
  * How to get informed when errors happen on production (receive an email with the stacktrace automatically)
  * How to use GitHub, where to look for stuff...
  * [Poetry/Python packages](https://github.com/SuperCoopBerlin/tapir/wiki/Python-packages-with-Poetry)
  * Faster page load with less database requests, silk profiling
