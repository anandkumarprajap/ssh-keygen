# Secure Two-Way SSH Communication Between Linux Servers

This project demonstrates secure, passwordless SSH communication between two Ubuntu Linux servers hosted on AWS EC2. Server-A and Server-B are configured with separate ED25519 SSH key pairs, enabling secure authentication in both directions. Server-A connects to Server-B using Server-A’s private key, while Server-B connects back to Server-A using Server-B’s private key. Public keys are securely stored in each server’s `~/.ssh/authorized_keys` file with appropriate file permissions. The project also covers AWS private IP communication, SSH troubleshooting, key management, Linux permissions, and Security Group configuration. This setup provides a practical foundation for secure server-to-server communication in DevOps and cloud environments.

## Server A 
![Image server-A.png](server-A.png)

## Server B
![Image server-B.png](server-B.png)

##📋 Complete Command Summary

![Image 1.png](1.png)

![Image 2.png](2.png)
