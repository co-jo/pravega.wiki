# Pull Requests
All submissions to the master are done through pull requests. If you'd like to make a change:

1. [[Create an issue|https://github.com/emccode/pravega/issues/new]] describing the problem / feature.
1. Fork a branch.
1. Make your change.
1. Verify all tests are passing and checkstyle is happy.
1. Submit a pull request.

# Code Style
There are style config files located [[here|https://github.com/emccode/pravega/tree/master/checkstyle]] for checkstyle, intelij, and eclipse. Use them.

# Lombok
Pravega uses [[lombok|https://projectlombok.org/]] to reduce boiler plate code. If you use an IDE you'll need to install a plugin to make the IDE understand it. See [[their instruction|https://projectlombok.org/download.html]] on how to do that.

# Threading


# Logging

To be consistent on what log levels mean what, use the following as a rough guide:

* Errors - Something bad happened that can't be automatically be handled. IE: There is no configured endpoint to connect to.
* Warnings - Something bad has happened that can be handled, but you still might want to alarm on if there is a ton of them. IE: A connection has dropped.
* Info - Anything that would be required to be known by someone looking at a log to understand the state of the server in order to make sense of a strange error that happened subsequently. Note that this should not be so frequent that it imposes a significant performance penalty. IE: "Connecting to host X."
* Debug - Information that is useful for debugging and would not impose a huge performance penalty. IE: "Event published successfully"
* Trace - Anything too detailed or frequent to be Debug.

Full stack traces should be logged at Error levels, but never at info levels or below. They should be logged at Warn level only if it is likely to have anything interesting. (IE: A connection drop would not).

