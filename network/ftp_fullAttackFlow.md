## 🔥 Yes this is another file of ftp this file tells full flow of ftp attack  

## 🔍 Enumeration & scaning
	. nmap -p 21 -sV -sC <target ip>

## 🔍 check anonymous access
	. ftp <target ip>
		. username: anonymous
		. password: anything
			. login successful yes this is misconfigured FTP allows public access 

## >_ FTP interaction commands
	command		purpose	
	. ls 		list file 
	. pwd		show present directory
	. cd		change directory
	. get(filename)	download file
	. put(filename) upload file
	. passive  	enable passive mode

## ✅ ❌ permission testing 
	
	.📥 check read access 
		. ls
		. get filename.txt
		
	.📤 check writeaccess
		. put filename.txt
			. if upload allowed -> there is write access it cause potential exploitation
			. if not -> read-only access

## 🎯 attack vectors

### 1. Anonymous Login
	
	. misconfigured FTP allows public access 

### 2. File upload exploit

	. if write access enable 
		. put shell.php
	. if web server exists 
		. http://target/shell.php
	. this exploit only works if web server exists and ftp upload files in web directory
	
### 3. Version-based exploit

	. find version-based exploit through searchsploit 
		e.g,
			. searchsploit wu-ftpd 2.4
			
### 4. Brute Force Attack
 
	. ftp allows n numuber of username and password entering, this is key to use brute force attack 
		e.g, 
			. hydra -l user -p password.txt ftp://<target>
			
### 5. Credential Sniffing

	. FTP traffic is plaintext
	. use Wireshark to capture credentials
	
## ⏩ Post-Exploitation

	. if shell gained 
		. check 
			. whoami
			. uname -a
			. sysinfo
			. suid
			. /etc/passwd
			
## 🔄 Pentesting Workflow

	1. scan port 21
	2. identify FTP version
	3. chek anonymous login
	4. test read/write permissions
	5. check web server exists(port 80/443)
	6. try file upload-> web shell
	7. search version based exploit
	8. perform brute force (if needed)
	9. credential sniffing (if your in the same network)
	
## 🔑 key insights 
	
	. FTP is usually an entry point, not final goal
		. Always check:
			. Anonymous access
			. File permissions
			. Service version
		. Combine FTP with other services (like HTTP) for exploitation
		
## ❌ common mistakes 
	
	. Assuming FTP gives shell directly
	. Ignoring version vulnerabilities
	. Not checking passive mode
	. Forgetting to test write permissions

## 🛠️ Tools used
	. nmap
	. ftp client
	. searchsploit
	. hydra
	. wireshark

## summary
	. FTP is:
		. insecure(plain text)
		. often misconfigured 
		
	. focus on:
		✔ Enumeration
		✔ Permissions
		✔ Exploitation paths

	
			
	
		
		
	

