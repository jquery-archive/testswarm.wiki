_Just getting started with TestSwarm? Check out the [README](https://github.com/jquery/testswarm/blob/master/README.md) and [wiki pages](https://github.com/jquery/testswarm/wiki/Home)._

This document describes how **TestSwarm** can be used in a large scale testing environment. Features:
* Fully **automated submissions of jobs** to TestSwarm
* The **swarm is automatically populated** with browser clients
* Events can be used to create additional **post-event actions** (such as IRC notifications).

Summary of used technologies:
* [node-testswarm](https://github.com/jzaefferer/node-testswarm)
* [node-browserstack](https://github.com/scottgonzalez/node-browserstack)
* [testwarm-browserstack](https://github.com/jzaefferer/testswarm-browserstack)
* [node-grunt](https://github.com/cowboy/grunt)

## Prerequisites
The following prerequisites are assumed to be installed already (this document does not cover setting that up, these software packages have their own manuals):
* Install [jQuery TestSwarm](https://github.com/jquery/testswarm) (obviously)
 * Create an account for your project in TestSwarm, and take note of the authToken for that account.
* Install [Jenkins](http://jenkins-ci.org/)<br>with the following plugins: <small>(depending on your repository you may need different ones)</small>
 * GitHub
* Account at BrowserStack (required to use the [http://www.browserstack.com/automated-browser-testing-api BrowserStack API])

Note that using Jenkins and BrowserStack is not a requirement for a working continuous integration environment with TestSwarm. TestSwarm itself is (although basic) a fine continuous integration framework on its own. If you prefer to use TestSwarm (instead of Jenkins) as the central manager of your workflow that is also possible. In that case you will have to find a different way to trigger jobs. For example you could write your own script (e.g. ran from cron) that checks your incoming source of commits (Self-hosted Git or SVN repo, GitHub, Gerrit, ..) and take care of copying the source at the current revision into a static directory and submit jobs from there.

Likewise using BrowserStack is not required. There are alternatives (check out [this StackOverflow post](http://stackoverflow.com/a/10387902/319266)), but those may or may not have an API that allows automatic starting and terminating of browsers. You can also populate your swarm manually by crowdsourcing it. If you can rely on that, go for it (and that's free, whereas BrowserStack (or other cloudbased solutions) may not be free).

## Build and submit with Grunt

_todo_

## Create job project in Jenkins

_todo_
