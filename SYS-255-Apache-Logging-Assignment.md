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
<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-494d9621-7fff-1ce2-c8f3-ee0fde65d4d4">

Field Name | ?test=1 event (successful), so ID the log fields and their values | totallyexist.html event (unsuccessful), so ID the log fields and their values (some will be same; others not)
-- | -- | --
| 1. Requesting IP Address | 10.0.5.150 | 10.0.5.150
| 2. Remote User | - | -
| 3. Authenticated User | - | -
| 4. Date and Time [day/month/year:hour:minute:second zone] | [21/Oct/2023:18:43:36 -0400] | [21/Oct/2023:18:44:20 -0400]
| 5. HTTP Method | GET | GET
| 6. Requested URL | /favicon.ico | /totallyexist.html
| 7. HTTP Protocol Version | HTTP/1.1 | HTTP/1.1
| 8. HTTP Status Code | 404 | 404
| 9. Response Byte Size | 209 | 215
| 10. URL Referred to Requester | http://web01-savannah/?test=1 | -
| 11. Browser Type | Mozilla 5.0 … | Mozilla 5.0 …

> The requested URL and HTPP status code sections are particularly interesting. I did not request /favicon.ico in the first test and the 404 error code was present, however, in the first test I was successful in reaching the file server’s webpage. This is likely due to the ending of the URL request I sent that read ?test=1, which isn’t the accurate location of the webpage, but my file server internally rewrote the URL. 

> The “-” means that nothing was returned for that field. 

</div><br /><!--EndFragment-->
</body>
</html>
 
Resources:
* https://www.loggly.com/ultimate-guide/apache-logging-basics/
* https://httpd.apache.org/docs/current/mod/mod_log_config.html
* https://httpd.apache.org/docs/2.4/logs.html
  - This one was especially helpful under "Common Log Format" 
* https://httpd.apache.org/docs/2.4/rewrite/remapping.html