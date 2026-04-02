#

## 🎯 Objective

	. this file explain what is ssh(secure shell) and how to enumeration, exploit ssh step by step

---

## 🧠 Concept Overview

* What it is
	. it is secure remote access protocol(encrypted)
* Why it exists
	. before this protocol everything goes plain text in the network, anyone can snif what is inside pocket, after this everything goes encrypted version. 
	
* Where it is used
	. Remote server administration 
	. Devolpers upload files to the remote server through(sftp)
	. cloud infrastructure

---

## ⚙️ How It Works (Step-by-Step)

### 1. TCP HANDSHAKE

	. SYN -> SYN,ACK -> ACK 

### 2. Version exchange

	. (client -> server) client send it's current ssh version
	. (server -> client) server send it's current ssh version

### 3. key exchange init

	. (client -> server) (server -> client)
	. contains
		. Supported ciphers
		. Key exchange algorithms
		. MAC algorithms
	. both pick common algorithms
	
### 4. Diffie-Hellman Exchange
	. (client -> server) (server -> client)
	. both shraes poblick key 

### 5. shared scret key 

	. key is never sent over natwork
	. derived mathematically
	
### 6. Encryption begains
	
	. from here everything is encrypted
	
### 7. Authentication

	. Authentication request (client -> server)
	. Authentication method (password/key)
	
### 8. shell start 
	
	. client get shell after successfull authentication
---

## 🔁 Flow Summary

	. TCP handshake → say hello → agree secret → lock tunnel → talk securely

---

## 🛠️ Enumeration

	. port 22 open
	. version detection
	. username enumeration
# commands
 
	. nmap -p 22 -sC -sV <tg ip>
	. hydra -L username.txt -P rockou.txt ssh://192.168.x.x
	. sftp usernmae@192.168.x.x
	. searchsploit <version> 
---

## 🔐 Security Insight (VERY IMPORTANT)

### 🔸 Attack 

	. defult credentials 
	. brute force
	. key abuse 
	. exploits 

### 🔸 Defense

	. Disable password login
	. Use keys
	. Fail2ban

---

## ❗ Common Mistakes

	. password login enable 
	. defult credentials
	. file write permission enable in web diractroy (sftp)

---

## 📌 Final Understanding

	ssh and sftp are more secure remote access/remote file transfer protocl but it is danger if missconfigurd 

---

