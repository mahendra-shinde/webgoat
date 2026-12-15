# Getting started with application security

WebGoat is a deliberately vulnerable Java web application. Its interactive lessons let you observe
common security failures, understand their impact, and learn how to prevent them. You need a browser
and basic familiarity with HTTP and web development; the introductory lessons cover the rest.

## Set up a safe lab

Run WebGoat only on a machine or isolated environment you control. It is intentionally insecure:
keep it off public and shared networks, never deploy it to production, and use only disposable
credentials and test data. Disconnect from the Internet while using the lab, as recommended in the
[README](../README.md); download the required software and image beforehand. Practice these
techniques only against systems you own or are explicitly authorized to test.

### Start with Docker

Install Docker, start its daemon, and download the image before disconnecting:

```shell
docker pull webgoat/webgoat
```

With a browser available on the same machine, run:

```shell
docker run --name webgoat -it -p 127.0.0.1:8080:8080 -p 127.0.0.1:9090:9090 webgoat/webgoat
```

The loopback-only port mappings keep the published ports off other network interfaces. Wait for
startup to finish, then open [WebGoat](http://localhost:8080/WebGoat), register a lab account, and
sign in. Port 9090 is for [WebWolf](http://localhost:9090), a companion application used in some
lessons. WebWolf can receive lesson email, host files, and display incoming requests; open it from
the wolf icon when a lesson calls for it.

Press `Ctrl+C` in the terminal to stop the container. To resume with its saved state, run
`docker start -ai webgoat`; do not remove the container if you want to keep its data. The Docker
image is a published release and may differ from this checkout.

### Run this checkout instead

To inspect or change the code you are running, install Git and Java 17, clone this repository, and
from its root run:

```shell
./mvnw clean install
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` in place of `./mvnw`. The Maven wrapper downloads Maven and dependencies
on first use, so prepare the build before disconnecting. Open
<http://localhost:8080/WebGoat> and register a lab account. By default, WebGoat and WebWolf bind
to `127.0.0.1`; leave those settings in place for a local lab. Stop the application with `Ctrl+C`.
See the [README](../README.md) for other installation options.

## Complete your first exercise

1. In WebGoat, open **HTTP Basics** from the lesson menu and read the introduction.
2. Open your browser's developer tools and select the **Network** tab. Enter a name in the first
   exercise and press **Go!**
3. Select the request in the network list. Examine its HTTP method, URL, submitted form data, and
   response. The page displays the name reversed by the server.
4. Continue to the quiz and use the browser tools to investigate the request and hidden field.
   Submit your answers and use the lesson feedback or hints if you get stuck.

The important habit is to connect what the browser sends with what the server does and returns.
Do not treat hidden fields or other client-supplied values as trustworthy.

## Suggested learning path

Work through each lesson's explanation and exercises before moving on:

1. **HTTP Basics**, **Developer Tools**, and **HTTP Proxies**: understand requests, responses,
   cookies, and how to inspect traffic. An intercepting proxy such as OWASP ZAP is optional for
   the proxy lesson; configure it only for your local lab.
2. **SQL Injection (intro)** followed by **SQL Injection (mitigation)**: see how untrusted input
   can affect a query, then learn to use parameterized queries.
3. **Cross Site Scripting** followed by **Cross Site Scripting (mitigation)**: examine how
   untrusted content reaches a browser and why context-aware output encoding matters.
4. **Insecure Direct Object References** and **Missing Function Level Access Control**: explore
   why servers must authorize access to each resource and operation.
5. Continue with **Secure Passwords**, **Cross-Site Request Forgeries**, or other lessons relevant
   to your work. Save the challenges for later; they are harder and do not provide hints.

For each assignment, record the entry point, trust boundary, observed result, impact, and a
defensive change you would make in a real application. Compare your conclusions with the
mitigation lessons rather than copying the deliberately insecure implementation.

## Connect the lesson to code

If you have the source checkout, look at
[`SqlInjectionLesson9.java`](../src/main/java/org/owasp/webgoat/lessons/sqlinjection/introduction/SqlInjectionLesson9.java):
the endpoint accepts request parameters and concatenates them into a SQL statement. Trace where
the values enter the query and consider how parameter binding would keep data separate from SQL
syntax. The corresponding lesson content is under
[`src/main/resources/lessons/sqlinjection`](../src/main/resources/lessons/sqlinjection).
WebGoat intentionally contains vulnerable examples; do not copy them into production.

## Troubleshooting

- **Page does not load:** Wait for startup, check the terminal logs, and confirm the URL includes
  `/WebGoat`. Check whether ports 8080 or 9090 are already in use before starting another instance.
- **Cannot reach WebWolf:** Confirm port 9090 is published and use the wolf icon or
  <http://localhost:9090>. Follow the relevant lesson's instructions for signing in and using it.
- **Progress disappeared:** Removing the Docker container removes its stored data. Restart the
  existing named container instead of creating a new one.
- **Build cannot download dependencies:** Reconnect only long enough to download the Maven wrapper
  and dependencies, then disconnect before using the lab.

For setup details and contributing, see the [README](../README.md) and
[contribution guide](../CONTRIBUTING.md).
