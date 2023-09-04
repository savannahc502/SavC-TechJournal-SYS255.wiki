![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/bf1af937-e0de-4b21-b8d1-4a0ea90afc6b)
`Image created by @hsanokklis`

_**Notes**_:

* DNS translates `the hostnames into IP addresses`. It is the phonebook of the internet. 
* `The root` is an invisible dot at the end of every fully qualified domain name.
* When the operating system does not know the IP address for a hostname (ex. www.champlain.edu), it goes to the `Resolving Name Server`, which knows the `root name servers`.
* If the root name server doesn't know the hostname, it will provide the `COM Top-Level Domain Server` address. 
* If the Top-Level Domain server doesn't know the hostname, it will provide the address for the `authoritative name servers`. These servers are fed information from the registrar, which is in charge of recording the address of a domain's name. 
> The Root --> Hostname --> OS Cache --> Resolving Name Server --> Root Name Server --> Top Level Domain Server --> Domain Registrar --> Authoritative Name Server

_**Authoritative & Non-Authoritative DNS Name Servers**_

<html><body>
<!--StartFragment-->

Type | Description
-- | --
Authoritative | This type of name server holds the record for a domain. It decides which records are being used.
Non-authoritative | This  is also known as a caching name server. It provides answer to questions  to clients. So your computer might ask this type of server for the IP  address of www.leaseweb.com. The caching name server then asks the name server for .com where leaseweb.com it's name server is. It gets a reply, and then asks the name servers of www.leaseweb.com. The image below explains the inner working of the system

<!--EndFragment-->
</body>
</html>Type	Description
Authoritative	This type of name server holds the record for a domain. It decides which records are being used.
Non-authoritative	This is also known as a caching name server. It provides answer to questions to clients. So your computer might ask this type of server for the IP address of [www.leaseweb.com.](http://www.leaseweb.com./) The caching name server then asks the name server for .com where [leaseweb.com](http://leaseweb.com/) it's name server is. It gets a reply, and then asks the name servers of [www.leaseweb.com](http://www.leaseweb.com/).


_**Further Resources**_

* Video from Lab: https://youtu.be/72snZctFFtA?feature=shared 
* Informative Website: https://kb.leaseweb.com/products/hosting/domain-name/domain-name-system-dns