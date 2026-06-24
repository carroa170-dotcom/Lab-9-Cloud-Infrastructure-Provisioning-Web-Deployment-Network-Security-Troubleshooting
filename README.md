# Lab-9-Cloud-Infrastructure-Provisioning-Web-Deployment-Network-Security-Troubleshooting
## Project Overview
This lab demonstrates the complete lifecycle of a cloud asset within Amazon Web Services (AWS). It covers provisioning a virtual Linux server, configuring system packages via the Command Line Interface (CLI), deploying an Apache web server, troubleshooting network/firewall configurations, and executing a secure decommissioning process.
### Skills Demonstrated
Cloud Infrastructure Provisioning: Deploying AWS EC2 instances.
Linux Systems Administration: Package management and environment adjustments.
Network & Cloud Security: Configuring stateful firewalls (AWS Security Groups) and rule propagation.
Operational Troubleshooting: Diagnosing connection failures and resolving CLI execution boundaries.
Step-by-Step Execution Log
### Step 1: Resource Exploration & Pre-Configuration Analysis
Opened the AWS Management Console to review the initial networking baseline.
Inspected the available infrastructure components before deploying the instances.

![image](https://github.com/user-attachments/assets/ec6b68b9-fe9d-461a-982b-83ddaedf3188)

### Step 2: Virtual Server Provisioning & Status Verification
Deployed an Ubuntu 26.04 LTS instance using a t3.micro instance type located in the Stockholm region (eu-north-1).
Verified that the system completed its initialisation phase and transitioned to a "Running" state with a public IPv4 address assigned (13.48.136.234).

![image](https://github.com/user-attachments/assets/3bd4b7b6-4c4f-441e-8020-0da4a560f15d)

### Step 3: Base Network Security Boundary Verification
Evaluated the active firewall settings attached to the newly generated security group (launch-wizard-1).
Confirmed that only Inbound Port 22 (SSH) was exposed to the public internet (0.0.0.0/0), creating an intentional connectivity barrier for standard web protocols.

![image](https://github.com/user-attachments/assets/49835bb9-a0eb-4080-b7d7-8c359a24c1cf)

### Step 4: CLI Environment Access & Initial Package Execution
Established a secure remote terminal session using EC2 Instance Connect.
Interacted with the system kernel and initiated the installation process for the web infrastructure.
Troubleshooting Note: Handled a minor command syntax error (susdo) by using the interactive shell suggestions to apply correct administrative privileges (sudo).

![image](https://github.com/user-attachments/assets/28bc09b2-0f95-4236-aab1-719f897892fa)

### Step 5: Web Server Component Compilation
Successfully finalised the deployment of the Apache2 HTTP service.
Confirmed that the service configuration scripts generated the required system symlinks, leaving the system running and listening internally.

![image](https://github.com/user-attachments/assets/011d2ad2-b4a9-4a53-9ad9-7d39591248f1)

### Step 6: Firewall Remediation & Live Site Verification
Issue: The web browser displayed a "Site cannot be reached" error due to the strict default firewall baseline verified in Step 3.
Resolution: Modified the Inbound Rules for launch-wizard-1. Resolved a brief validation block ("CIDR block a security group...") by ensuring the existing SSH rule remained correctly configured while adding a new rule for HTTP (Port 80) open to 0.0.0.0/0.
Outcome: The live site successfully resolved globally using the server's public IP address ([http://13.48.136.234](http://13.48.136.234)).

### Step 7: Secure Lifecycle Decommissioning
Concluded the lab operations by safely terminating the EC2 instance to enforce a strong security posture and guarantee zero cost runoff.
Monitored the console until the state transitioned permanently to Terminated.

![image](https://github.com/user-attachments/assets/352b37b4-e281-4d21-a1fc-5eeb1381a498)

### Figure 7: AWS Management Portal and Authentication Boundary. 
This screenshot documents the primary AWS Management Console portal interface accessed at the end of the lab lifecycle. It verifies the session boundary and confirms the external cloud administrative environment used to orchestrate, monitor, and securely close the infrastructure assets for Lab 9. 

![image](https://github.com/user-attachments/assets/6ca4a9f7-e746-4674-b0ea-a91d2ad850af)

# Conclusion
The successful execution of Lab 9 demonstrates a solid understanding of foundational Cloud Engineering principles, specifically within infrastructure deployment, systems administration, and network security management. By launching an Ubuntu 26.04 LTS instance on AWS EC2, configuring a live Apache2 web server entirely via the Command Line Interface (CLI), and diagnosing live firewall restrictions, the lab successfully bridged theoretical networking models with practical cloud operations.

A key takeaway from this exercise was the critical role of stateful firewalls (AWS Security Groups) in securing cloud assets. The operational challenge encountered when the web server was initially unreachable highlighted the importance of security-by-default postures, where traffic must be explicitly permitted (appending Port 80 for HTTP) rather than left open. Additionally, completing the full lifecycle by permanently terminating the instance reinforces best practices in cloud cost optimisation, asset management, and removing potential attack vectors from the public internet.

This hands-on case proves readiness for cloud infrastructure tracking, environment validation, and secure decommission procedures required in modern DevOps and Cloud Engineer roles.

