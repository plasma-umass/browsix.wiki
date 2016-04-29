The goal of an init system for Browsix is to make it easy to run a collection of
server processes (like redis, a sql server, one or more HTTP servers)
in a client-side web application, in a declarative way.  For example:

https://meme.bpowers.net/

This is a little web application that has a JavaScript/HTML UI, and
talks to a Go HTTP server to generate images.  The client-side
JavaScript can route requests to 1 of 2 places: an amd64 binary
running on Amazon EC2, or to a Browsix process running in the browser.
I've got some custom JavaScript to start up the server under browsix (
https://github.com/plasma-umass/browsix/blob/master/examples/meme-service/frontend/app/scripts/main.js#L104
), but its sort of hacky, and I had to write a systemd unit file
anyway to have it run serverside (
https://github.com/plasma-umass/browsix/blob/master/examples/meme-service/server.service.in
).

Doing things manually (and different for server vs. Browsix) like this
works _ok_, but if that server depended on anything else (like a
database, or another small HTTP server), it would get annoying quick.
I would have to manually make sure each dependency was started, and
each dependency of a dependency, before starting the HTTP server -
which is the sort of service supervision/dependency management thing
init systems do.  So the goal of an init system here is to provide the
same sort of process supervision + runtime dependency management that
applications can depend on when they deploy to the cloud, in the
browser.  Ideally in such a way that deploying a web application to
the cloud uses as much of same process/file formats as makes sense for
deploying it to Browsix.

With that in mind, It isn't that I think shell scripts are
intrinsically bad, shell scripts are fine, I write scripts almost
every day.  It is more that I think they're overkill for what we need,
and add unnecessary complexity.  The key difference to is is that one
is a declarative config file (systemd unit files), vs. an imperative,
turing complete programming language.
