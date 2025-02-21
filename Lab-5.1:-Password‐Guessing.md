# How to password guess

use the tool cewl to pull all words off the website so they can be mangled into possible passwords:

`cewl -d 2 -m 5 -w docswords.txt https://example.com`

Use rsmangler as follows to mangle the words into possible passwords

![image](https://github.com/user-attachments/assets/dbe04a45-8c43-41d1-af5f-d781872f119a)

use hydra as follows to use the rsmangler passwords to bruteforce the websites admin portal

![image](https://github.com/user-attachments/assets/a63f0b4c-eada-4193-b4cc-6e85aeb35ce8)
 
to find the admin portal use dirb as follows 

![image](https://github.com/user-attachments/assets/1d1e691c-000b-473c-ae9e-0ef56c734003)
