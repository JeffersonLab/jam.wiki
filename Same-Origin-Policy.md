## Overview
The [Same Origin Policy](https://en.wikipedia.org/wiki/Same-origin_policy) built into web browsers is a security constraint that prevents scripts running in a web browser from making requests to URLs that have a different host or port than the running script came from.  This constraint is overly restrictive in many scenarios, and specifically when a remote web data API is intended to be shared. 

The Same Origin Policy applies to more than just JavaScript data APIs (for example: web fonts). However we're mostly concerned with web data APIs.

## Remote Data API Solutions

### Proxy
Since the Same Origin Policy is enforced by the web browser, a common solution is to update the app that is attempting to consume data from a remote source to instead consume from a local proxy endpoint (create a new Servlet in Java for example).  This way, the request to the remote data API is actually coming from the local server side, and Same Origin no longer applies.  This is probably the most flexible solution as it doesn't require the remote data API to do anything. 

Often apps are hosted on the same origin behind a proxy for organizational purposes anyways, and in this case Same Origin is side-stepped, for example the many apps on ace.jlab.org.  This scenario is slightly different than the in-app proxy approach (custom Servlet) in that it is often environment specific (production vs development).

### CORS
[Cross Origin Resource Sharing (CORS)](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) is a way to bypass the same origin policy. However, it requires the remote host with the data API to participate, so doesn't apply if you don't control it and it isn't set up to allow all origins / your origin.

In production, relying on a shared HAProxy such as ace.jlab.org, is ideal (though not always possible for all related apps to be behind same proxy server).  However, when developing and testing, this shared proxy scenario must be recreated, even for localhost.  Three common possibilities: 

 1. You could spin up a Container for the remote service, but then would also need to spin up a Container with HAProxy or similar as well to allow sharing of the same port.  
 2. Create a proxy endpoint directly in the app - then either use container for remote service or a fixed test server like acctest.acc.jlab.org.
 3. Configure a fixed test server such as acctest.acc.jlab.org to use CORS allow from any. 

### Others
There are other possible work-arounds as well, such as JSONP, but they're generally historical and not recommended.

## See Also
- [myquery CORS](https://github.com/JeffersonLab/myquery?tab=readme-ov-file#cors)
- [Tomcat CORS Filter Source](https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/filters/CorsFilter.java)