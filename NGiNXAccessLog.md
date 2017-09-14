#### NGINX Access Log format 
NGINX Access log related configuration is in the file: `vi /etc/xcollector/grok_nginx.yml`

XCollector looks for NGINX access logs by default at the following location: `/var/log/nginx/access.log`. If your access logs are in a different location, update the `input.path` option to the right location

Check if the current log format is supported out of the box. combined log format check if `/etc/nginx/nginx.conf` has:
     * an entry `access_log logs/access.log combined;`
     * OR you are using the default values for `http.log_format` and `http.access_log` options, which look like this:  
       ![image](/uploads/89272e6359ccb3b5c9f80e211f1f4f18/image.png)

If your access log is supported out of the box, no more changes are necessary to the configuration. However, it is *RECOMMENDED* that you enable APPTUIT EXTENDED LOG FORMAT on NGINX to get richer metrics on response times, upstream latency etc. To enable the apptuit extended format, change `http.log_format` and `http.access_log` options in `/etc/nginx/nginx.conf` to: 
   ![image](/uploads/41bb4ad20eaa9e96e51a03a3a1b1045b/image.png) 
 
If your current access log format is not supported out of the box (and not APPTUIT EXTENDED LOG FORMAT), then we recommend:
   1. Verify that the following fields are enabled in the log: ``
   1. Create patterns as described in [CustomGrokPatterns](CustomGrokPatterns)
   1. Edit the `/etc/xcollector/grok_nginx.yml` file and update `grok: additional_patterns:` sections with with the correct patterns