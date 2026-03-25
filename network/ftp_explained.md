#

## 🎯 Objective

To provied a standardized method for reliable file transfer between a client and a server over network no encryption(plain text).

---

## 🧠 Concept Overview

* What it is FTP?
	. FTP is file transfer protocol to share files between user and remote server. 
---

## ⚙️ How It Works (Step-by-Step)

### 1. Client Connects to Server (Control Channel)

	. Client initiates connection to port 21 this is called controll channel
	  
### 2. Authentication
	
	. Client send credentials:
		. USER username
		. PASS password
	. Tow possibilitied os authentication:
		. Authenticated login(valid user)
		. Anonymous login(if allowed)

### 3. Command exchange
	. Now client send FTP commands via cotroll channel
		e.g
			LIST   → list files
			PWD    → show directory
			CWD    → change directory
			RETR   → download file
			STOR   → upload file

### 4. Data Connection setup
	. FTP creates a separate connetion for data transfer
		. Two modes
			1. Active mode
				. Client tells server its IP + port
				. Server connects back to client			

			2. Passive mode
				. client request passive mode
				. server replies with ip+port
				. client connect to the port
				
### 5. Data transfer happens 
	. client upload data or donwload data here
	
### 6. close data connection
	. After transfer completes
	. data connection will closed 
	
### 7. session ends
	. client send exit or bye 
	. server responds 221 goodbye
---

## 🔁 Flow Summary

Client connects → authenticates → sends commands → data connection created → file transfer → connection closed

## 📌 Final Understanding
	. it is insecure(plaintext)
	. a common entry point in pentesting

## ✅ Status
* [✅] Basic understanding
* [ ] Practiced
* [ ] Advanced level
