# picoCTF - Failure Failure

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Welcome to Failure Failure — a high-available system.

This challenge simulates a real-world failover scenario where one server is
prioritized over the other.

A load balancer stands between you and the truth — and it won't hand over the
flag until you force its hand.

You can begin your journey here to try and retrieve the flag.

For reference:

The HAProxy configuration used in this challenge is available here.

The application code is available here

## Solution

We'll begin by viewing `app.py` source file in order to understand the structure
of the web application. The most interesting part of the code is lines 30 and
31\. We can see that if we are somehow able to set the environment variable
`IS_BACKUP` to `yes`, then the application will ostensibly return a response
containing the flag.

Next, we'll view the `haproxy.cfg` file to see what kind of configuration the
load balancer is using. Even if we are unfamiliar with HAProxy and its
configuration format, we may be able to glean that the `IS_BACKUP` environment
variable may be tied to the server labeled `s2` in the `backend servers` section
as shown below:

    backend servers
        option httpchk GET /
        http-check expect status 200
        server s1 *:8000 check inter 2s fall 2 rise 3
        server s2 *:9000 check backup inter 2s fall 2 rise 3

We can consult HAProxy's configuration manual to help understand the meaning of
some of these settings (precise use of the "find" feature in browsers will prove
helpful here). The manual provides the following definitions:

* `option httpchk <method> <uri>`: Enables HTTP protocol to check on the servers
health
* `http-check expect ...`: Add a specific http-check rule for a "httpchk"
healthcheck.

In particular, the `inter`, `fall`, and `rise` keywords seem esoteric:

* `inter <delay>`: The "inter" parameter sets the interval between two
consecutive health checks to &lt;delay&gt; milliseconds.
* `rise <count>`: The "rise" parameter states that a server will be considered
* as operational after &lt;count&gt; consecutive successful health checks.
* `fall <count>`: The "fall" parameter states that a server will be considered
* as dead after &lt;count&gt; consecutive unsuccessful health checks.

Given this information, we can predict that the main server will fail if we can
get a non-200 response status from the `/` URL using the `GET` method twice
within two seconds. If we can get the backup server (presumably the server
labeled `s2`) to serve us by making the main server fail, we may be able to
retrieve the flag.

Referring back to the application code, we can get the server to respond with a
non-200 status by exceeding the rate limit. In order to do that, all we have to
do is send more than 300 requests in under a minute. We could write a Python
script to do this. However, following one-liner will also suffice:

   printf "GET / HTTP/1.1\n\n%0.s" {1..500} |
   nc mysterious-sea.picoctf.net 57629 | grep -o "picoCTF{.\*}" | uniq 

This line sends 500 minimal HTTP requests to the server and filters out non-flag
response text. The `uniq` filter is only used to prevent the console from being
filled with flags in the case that multiple responses contain the flag. Note
that this command may need to be run a few times (usually 2 or 3) before a flag
is printed.

**SOLVED**

## Notes

### HAProxy

* HAProxy is a load-balancer/reverse proxy service. Documentation on their
configuration language can be found on their
[website](https://docs.haproxy.org/dev/configuration.html).

### Python Flask

* The `dotenv` module is used import environment variables from a `.env`
configuration file. These environment variables can then be accessed from
`os.environ`. This is done with a single call to `load_dotenv()`.

* The `flask_limiter` module provides the `Limiter` class which is used to add
rate limiting to `Flask` applications.
