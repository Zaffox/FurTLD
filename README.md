# FurTLD
A shitty way for .fur TLDs to sorta work

How to get it to work

set up DNSmasq to redirect all .fur TLDs to a local server(Raspberry Pi, Mini PC, etc.) running nginx
example DNSmasq config "address=/test/192.168.1.x"
(just figure out how to do it yourself)
set the nginx website to the index.html in the root of this repo

how it works
The index.html checks the current URL by window.location.hostname

It pulls the HTML file from /Webpages and sticks it into a iframe


if you want a webpage here just ask,
rules:
just use it as a socials link page, everything must fit into 1 HTML file (you can add images separately), no complex JavaScript shenanigans (basic stuff is fine) and no IP logging

