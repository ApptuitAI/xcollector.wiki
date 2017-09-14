### Pre-requisites
 * An [apptuit.ai](https://apptuit.ai) account
 * Access token for your account

### For YUM based distros

 1. Download and install latest version
    * Option A: Install using web URL
      * Get the download link to latest release from the [Releases Page](https://github.com/ApptuitAI/xcollector/releases)  
        ![](screenshots/DownloadRelease.png)
      * Install using the link:  
        `yum install https://github.com/ApptuitAI/xcollector/releases/download/apptuit-v0.6.0/xcollector-0.6-1.x86_64.rpm`  
    * Option B: Install from local file
      * Download the latest version the [Releases Page](https://github.com/ApptuitAI/xcollector/releases)  
        `wget https://github.com/ApptuitAI/xcollector/releases/download/apptuit-v0.6.0/xcollector-0.6-1.x86_64.rpm`
      * Install the collector  
        `yum --nogpgcheck localinstall xcollector-0.6-1.x86_64.rpm`
 1. Update token in the config
    * `vi /etc/xcollector/xcollector.yml`
    * Change `access_token: "PASTE_ACCESS_TOKEN_HERE"` to `access_token: "<TOKEN>"`
 1. XCollector adds a default "host" tag to all the metrics. You can add additional global tags (like environment="production" or data_center="us-east-1a" etc) to all the metrics generated on this instance. To add global tags:
    * `vi /etc/xcollector/xcollector.yml`
    * Un-comment the tags section and enable the tags relevant to your environment
 1. If you are running nginx, verify log file format: [NGiNXAccessLog](NGiNXAccessLog)
 1. If you are running tomcat, change your log configuration as described in: [TomcatAccessLog](TomcatAccessLog)
 1. Start the collector:  
    `service xcollector start`
 1. In case of trouble with xcollector on startup look at:  
    `service xcollector status`  
    `/var/log/boot.log `  

### For APT based distros

TODO
