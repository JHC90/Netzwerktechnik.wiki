<h1>URL-Call</h1>

1. DNS-Auflösung
2. Kommunikation mit dem Webserver

Kann gut in Wireshark beobachtet werden



# Basic-Steps

* You enter a URL into a web browser
* The browser looks up the IP address for the domain name via DNS
* The browser sends a HTTP request to the server
* The server sends back a HTTP response
* The browser begins rendering the HTML
* The browser sends requests for additional objects embedded in HTML (images, css, JavaScript) and repeats steps 3-5.
* Once the page is loaded, the browser sends further async requests as needed.