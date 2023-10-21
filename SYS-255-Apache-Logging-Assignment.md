**Apache Logging**
* Nearly every linux/unix service stores logs in the /var/log directory.  HTTPD is no exception.  HTTPD logs are stored in /var/log/httpd.  These logs are critical for both systems administration and security.

Setup: 
* First complete a successful HTTP request to http://web01-savannah/?test=1, and then an HTTP request to the nonexistent http://web01-savannah/totallyexist.html. 
* This will populate the logs we are about to examine. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/12788e22-ae8a-4afd-866a-a96199c09bdf)
* SSH into the web01-savannah
* `ls /var/log/httpd` will show you the two categories of the httpd logs: access_log and error_log
* `tail -n 3 /var/log/httpd/access_log` will show the most recent three http requests that were logged, including the two tests we just conducted. 

Using OSINT and Research, I completed the table below to examine the fields of this log: 
 
Resources:
* https://www.loggly.com/ultimate-guide/apache-logging-basics/
* https://httpd.apache.org/docs/current/mod/mod_log_config.html
* https://httpd.apache.org/docs/2.4/logs.html
  - This one was especially helpful under "Common Log Format" 