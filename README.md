# application-load-balancer-project
High Availability web architecture on Amazon Web Services using 2 EC2 instances and 1 Application Load Balancer to distribute traffic across multiple servers.

Implemented Application Load Balancer with Multiple EC2 Instances on Amazon Web Services ☁️

Today I successfully implemented a practical hands-on project on AWS Load Balancing, where I deployed a highly available web setup using multiple servers.

🚀 Architecture Summary:
➡️ 2 EC2 Instances (Backend Servers)
➡️ 1 Application Load Balancer (Single Entry Point)

Here’s what I did step-by-step:

🔹 Launched 2 EC2 Instances
🔹 Deployed a website on both instances
🔹 Configured Security Groups and allowed HTTP (Port 80) access
🔹 Created a Target Group and registered both instances
🔹 Set up 1 Application Load Balancer
🔹 Attached the Target Group to the Load Balancer
🔹 Verified traffic distribution between both instances

✅ Website is accessible through one Load Balancer DNS
✅ Traffic is distributed between two backend instances
✅ Improved availability and fault tolerance achieved

This project helped me understand:
• How one Load Balancer manages multiple instances
• Importance of Security Groups
• Target Groups & Health Checks
• Basics of High Availability Architecture

Hands-on learning like this makes cloud concepts much clearer 🚀
Currently exploring more in Cloud Computing & AWS Architecture.
