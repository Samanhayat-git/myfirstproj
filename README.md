# Mule Salesforce Account Sync Integration

##  Project Overview
This project demonstrates cross-org Salesforce data synchronization using MuleSoft.

The integration securely authenticates with two Salesforce orgs using OAuth 2.0 Client Credentials flow and synchronizes Account records from Source Org to Target Org.

---

## Architecture

Source Salesforce Org  
↓  
MuleSoft Integration Layer  
↓  
Target Salesforce Org  

---

## Security Implementation

- OAuth 2.0 Client Credentials Flow
- Secure Properties for credential storage
- Sensitive data excluded using .gitignore
- GitHub Secret Scanning compliant

---

## ⚙️ Tech Stack

- MuleSoft 4
- Anypoint Studio
- Maven
- Salesforce REST APIs
- OAuth 2.0
- Git & GitHub (SSH based)

---

##  Integration Flow

1. Scheduler triggers every 2 minutes  
2. Generate OAuth token for Source Org  
3. Generate OAuth token for Target Org  
4. Fetch Accounts from Source Org  
5. Transform data using DataWeave  
6. Create Accounts in Target Org  

---

## Project Structure
src/
├── main/
│ ├── mule/
│ ├── resources/
│
pom.xml
mule-artifact.json

---

##  How to Run

1. Import project into Anypoint Studio  
2. Configure secure.properties locally  
3. Run as Mule Application  
4. Monitor logs for execution  

---

##  Important Notes

- Secure credentials are not stored in GitHub
- Use local secure.properties file
- Regenerate OAuth secrets if exposed

---

##  Author

**Saman Fatma**  
MuleSoft & Salesforce Developer  
