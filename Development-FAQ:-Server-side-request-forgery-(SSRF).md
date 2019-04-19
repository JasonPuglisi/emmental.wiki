## 1. How would you fix your code so that this issue is no longer present?

The code was originally well-protected against SSRF. It checked to make sure that video upload URLs (the code being exploited) were not raw IP addresses or belonging to localhost. It also ensured that URLs had a TLD, meaning local Docker hostnames such as //nginx_proxy would not resolve. With these checks in place, it wouldn't be possible to access internal resources. The requests code also does not accept file URIs.

That being said, an issue still exists where requests can be sent to arbitrary websites and save returned content onto our own site. To fix this, there should be a number of checks on the downloaded/requested content. First, there should be a size limit imposed. Second, it might be worth checking the first few bytes of the files to ensure they're actually videos. In a professional environment, it might be worth using specialized software to try rendering/playing the video in order to make sure the file actually contains video content.


## 2. How does your test demonstrate SSRF as opposed to just accessing any old endpoint?

Both the automated test and the video demonstration access an internal resource served by the NGINX proxy on port 3000. This port is exposed by docker-compose only on the internal network. Nobody on the internet can reach port 3000, but other docker containers can do so by making a request to NGINX like `http://nginx_proxy:3000/status`. NGINX is configured to return a simple success message on the `status` endpoint to verify that it's running.