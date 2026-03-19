# DNS Resolution Process

## 🎯 Objective
Understand how a domain name (e.g.,example.com) is translated into an ip address.

## 🧠 Concept Overview
* What is dns
	DNS(Domain Name System) is a distributed system that maps domain name to ip address.
	
## ⚙️ How It Works (Step-by-Step) 
### 1. Browser cache
	. The browser first checks its internal DNS cache 
	. if found -> returns ip immediately 

### 2. OS cache
	. if not in browser -> checks OS-level cache
	. Example: /etc/hosts or system DNS cache
	
### 3. Recursive Resolver (ISP/Public DNS) 
	. Request goes to DNS resover (e.g.,ISP or public DNS like 8.8.8.8)
	. Resolver is responsible for finding answer 
	. Resover checks its internel cache if found return ip 
	
### 4. Root server
	. if not in resolver, resolver send queries to root server 
	. Root server responds with TLD server information to resolver (e.g., .com, .org, .edu, etc...)
	
### 5. TLD server
	. Resolver queries TLD server (.com)
	. TLD respond with authoritative name server
	
### 6. Authoritative server 
	. Resolver queries authoritative server
	. Authoritative server returns ip address of given domain name
	
### 7. Respond to clint 
	. Reslover send ip back to clint
	. Browser initiates connection using ip
	
## 🔁 Flow Summary
	 clint -> Resolver -> Root -> TLD -> Authoritative -> Resolver -> Clint
	 
## 📦 Example
	Domain:	github.com
	
	. Query sent to resolver
	. Resover contects:
		. Root -> ".com"
		. TLD -> goole NS 
		. Authoritative -> ip(e.g., 12.98.x.x)

## ⚡ Key Concepts
	. Recursive Query → Resolver does all work
	. Iterative Query → Server gives referral, not full answer
	. Caching → Improves speed and reduces traffic
	. TTL (Time To Live) → Cache expiration time
	
## 🔐 Security Insight 
 # DNS Spoofing / Cache Poisoning
	. Attacker injects fake DNS response
	. Redirects user to malicious site
 # DNS Enumeration
    Gathering subdomains using tools like:
	. dig
	. nslookup
	. dnsenum
	 
## 🛠️ Commands
	. dig example.com
	. nslookup example.com
	
## 📌 Final Understanding
	. DNS is hierarchical, distributed system that resolves domain name through multiple layers, starting form cach and ending from authoritative server.
	
## ✅ Status

* [ ] Basic understanding
* [✅] Practiced
* [ ] Advanced level

	

 
