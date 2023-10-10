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
Non-authoritative/Recursive/Revolving | This  is also known as a caching name server. It provides answer to questions  to clients. So your computer might ask this type of server for the IP  address of www.leaseweb.com. The caching name server then asks the name server for .com where leaseweb.com it's name server is. It gets a reply, and then asks the name servers of www.leaseweb.com. 

`Text in this Section From https://kb.leaseweb.com/products/hosting/domain-name/domain-name-system-dns`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/5ccd3424-475c-413b-919b-cbd1c30af824)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS255/assets/113316987/fef0be64-f4a2-4f24-a65c-38276e7b6159)

`Images From https://www.cloudflare.com/learning/dns/what-is-dns/`

_**Cloudflare's 8 Steps in a DNS Lookup:**_
1. A user types ‘example.com’ into a web browser and the query travels into the Internet and is received by a DNS recursive resolver.
2. The resolver then queries a DNS root nameserver (.).
3. The root server then responds to the resolver with the address of a Top Level Domain (TLD) DNS server (such as .com or .net), which stores the information for its domains. When searching for example.com, our request is pointed toward the .com TLD.
4. The resolver then makes a request to the .com TLD.
5. The TLD server then responds with the IP address of the domain’s nameserver, example.com.
6. Lastly, the recursive resolver sends a query to the domain’s nameserver.
7. The IP address for example.com is then returned to the resolver from the nameserver.
8. The DNS resolver then responds to the web browser with the IP address of the domain requested initially.
> Once the 8 steps of the DNS lookup have returned the IP address for example.com, the browser is able to make the request for the web page:
9. The browser makes a HTTP request to the IP address.
10. The server at that IP returns the webpage to be rendered in the browser (step 10).

`Text in this Section Copied From https://www.cloudflare.com/learning/dns/what-is-dns/`

_**Further Resources**_

* Video from Lab: https://youtu.be/72snZctFFtA?feature=shared 
* Informative Website: https://kb.leaseweb.com/products/hosting/domain-name/domain-name-system-dns
* Informative Website: https://www.cloudflare.com/learning/dns/what-is-dns/