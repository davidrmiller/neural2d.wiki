Overview
--------

The neural2d console program contains an embedded web server that provides an interface through a web browser.

The embedded web server uses only C++-11 and standard POSIX sockets provided by the headers &lt;sys/socket.h> and &lt;netinet/in.h>.

The integrated web server has been tested on Linux systems. It appears that a Windows port should be possible given the information in [http://msdn.microsoft.com/en-us/library/ms740096%28VS.85%29.aspx](http://msdn.microsoft.com/en-us/library/ms740096%28VS.85%29.aspx).

Theory of operation
-------------------

When the web server is started with a call to WebServer::start(), it launches a thread that opens a socket and listens to the specified port. It also initializes an HTTP response page by reading and parsing the file http-response-template.txt. That file is a template that the web server uses to dynamically create an HTTP response when needed.

The HTML page defined by http-response-template.txt contains an HTML page in which each &lt;input> element is wrapped in a &lt;form> element. When the user changes a field, it causes a submit() of the form, which includes just the single element inside the enclosing form element. The neural2d program receives this as a GET or POST, extracts the information about the changed form field, updates internal state, and sends back an HTTP reply with an updated HTML page.

When the web server constructs an HTTP response, it does so by inserting a series of JavaScript variable assignments into the middle of the response template. The template contains sufficient JavaScript logic to display the GUI fields properly.
