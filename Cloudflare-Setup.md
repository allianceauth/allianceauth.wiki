CloudFlare offers free SSL and DDOS mitigation services. Why not take advantage of it?

## Setup Protection

You’ll need to register an account on [CloudFlare’s site.](https://www.cloudflare.com/)

Along the top bar, select `Add Site`

Enter your domain name. It will scan records and let you know you can add the site. Continue setup.

On the next page you should see an A record for yourdomain.com pointing at your server IP. If not, manually add one:

    A    yourdomain.com     my.server.ip.address     Automatic TTL

Add the record and ensure the cloud under Status is orange. If not, click it. This ensures traffic gets screened by CloudFlare.

If you want forums or kb on a subdomain, and want these to be protected by CloudFlare, add an additional record for for each subdomain in the following format, ensuring the cloud is orange:

    CNAME     subdomain         yourdomain.com       Automatic TTL

CloudFlare blocks ports outside 80 and 443 on hosts it protects. This means, if the cloud is orange, only web traffic will get through. We need to reconfigure AllianceAuth to provide services under a subdomain. Configure these subdomains as above, but ensure the cloud is not orange (arrow should go around a grey cloud).

## Redirect to HTTPS

Now we need to configure the https redirect to force all traffic to https. Along the top bar of CloudFlare, select `Page Rules`. Add a new rule, Pattern is yourdomain.com, toggle the `Always use https` to ON, and save. It’ll take a few minutes to propagate. 

![infographic](http://i.stack.imgur.com/VUBvo.jpg)

## Update Auth URLs

Edit settings.py and change the following values:
 - [FORUM_URL](https://github.com/R4stl1n/allianceauth/wiki/Settings#forum_url) = `os.environ.get('AA_FORUM_URL', "http://forums.mydomain.com")` if forums are on a subdomain
 - [IPBOARD_ENDPOINT](https://github.com/R4stl1n/allianceauth/wiki/Settings#ipboard_endpoint) = `os.environ.get('AA_IPBOARD_ENDPOINT', 'http://forums.mydomain.com/ipboard/interface/board/index.php')` if forums are on a subdomain
 - [JABBER_URL](https://github.com/R4stl1n/allianceauth/wiki/Settings#jabber_url) = `os.environ.get('AA_JABBER_URL', "jabber.yourdomain.com")`
 - [OPENFIRE_ADDRESS](https://github.com/R4stl1n/allianceauth/wiki/Settings#openfire_address) = `os.environ.get('AA_OPENFIRE_ADDRESS', "http://jabber.yourdomain.com:9090")`
 - [MUMBLE_URL](https://github.com/R4stl1n/allianceauth/wiki/Settings#mumble_url) = `os.environ.get('AA_MUMBLE_URL', "mumble.yourdomain.com")`
 - [TEAMSPEAK3_PUBLIC_URL](https://github.com/R4stl1n/allianceauth/wiki/Settings#teamspeak3_public_url) = `os.environ.get('AA_TEAMSPEAK3_PUBLIC_URL', 'ts.yourdomain.com')`

And there we have it. You’re DDOS-protected with free SSL.