<img width="466" height="169" alt="image" src="https://github.com/user-attachments/assets/898f3c9f-73c9-462f-8c7d-2d248c34adf8" />

<img width="628" height="268" alt="image" src="https://github.com/user-attachments/assets/4c5cecef-5a8c-46bd-90f3-5321f5e3376d" />

### Azure Keyvaluts 
<img width="993" height="283" alt="image" src="https://github.com/user-attachments/assets/618ebf50-abf2-4356-9634-46a34ee1f03c" />

### Install GitLeaks 
```xml
GITLEAKS_VERSION=$(curl -s "https://api.github.com/repos/gitleaks/gitleaks/releases/latest" | grep -Po '"tag_name": "v\K[0-9.]+')
wget -qO gitleaks.tar.gz https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz
sudo tar xf gitleaks.tar.gz -C /usr/local/bin gitleaks
gitleaks version

git clone https://github.com/Bharathreddyd3297/JulyGitleaks.git

Scan the git repos 

$gitleaks detect --soruce .

$gitleaks detect --soruce . -v 

custom scan file : gitleaks.toml 
$vi .gitleaks.toml 
```
$gitleaks detect --soruce . --config .gitleaks.toml 
$gitleaks detect --soruce . --config .gitleaks.toml --report-format json --report-path gitleaks.json 



### Create Key Vault 
Step 1: Create Key Vault and then assign the role : Key Vault Secret Officer on Key Vault Service and add your user name 
and establish the connection b/w Azure Cloud and Azure Devops so assign this role on Service Connection 
<img width="799" height="305" alt="image" src="https://github.com/user-attachments/assets/71ab4c6d-b8be-4018-b2fc-74449da05f0f" />
