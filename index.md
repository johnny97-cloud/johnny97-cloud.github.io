---
layout: "default"
title: "🚀 debian-hybrid-setup - Set Up Your Debian Server with Ease"
description: "🔧 Set up a secure Debian server easily with our step-by-step guide and tested scripts for Debian 12/13, perfect for labs, VPS, or small businesses."
---
# 🚀 debian-hybrid-setup - Set Up Your Debian Server with Ease

[![Download Latest Release](https://img.shields.io/badge/Download%20Latest%20Release-v1.0.0-blue.svg)](https://github.com/johnny97-cloud/debian-hybrid-setup/releases)

## 📜 Description

Welcome to the **debian-hybrid-setup** project! This repository provides simple Bash scripts and powerful Ansible playbooks to help you set up a secure Debian 13 server. Whether you are working in a home lab or a production environment, our setup covers essential services like Samba, NFS, Apache, MariaDB, SSH, and more, all tailored for your convenience.

## 🚀 Getting Started

Follow these steps to set up your Debian server quickly and securely:

1. **Ensure Your System Meets Requirements**  
   Before you begin, make sure you have Debian 13 installed on your server. You should also have administrative access to install software and run scripts.

2. **Download the Setup Package**  
   Visit this page to download:  
   [Download Latest Release](https://github.com/johnny97-cloud/debian-hybrid-setup/releases)

3. **Extract the Files**  
   Once downloaded, extract the contents of the ZIP file to a suitable location on your machine. You can usually do this by right-clicking the file and selecting "Extract All."

4. **Open Terminal**  
   Use the terminal to navigate to the extracted folder. You can open the terminal by searching for "Terminal" in your applications menu.

5. **Run the Setup Script**  
   Inside the folder, you should see a file named `setup.sh`. To run it, type the following command:
   ```bash
   chmod +x setup.sh
   ./setup.sh
   ```
   This script will configure your server automatically. Follow any prompts that appear.

## 🔧 Configuration Options

The Bash scripts and Ansible playbooks allow for customizable configurations. Here are some key areas you can adjust based on your needs:

- **Samba Configuration**: Easily set up network shares accessible from Windows or Linux devices.
- **NFS Setup**: Configure NFS to share files across networks efficiently.
- **Web Server Configuration**: Deploy Apache with a secure setup for web hosting.
- **Database Setup**: Install and configure MariaDB for your data needs.
- **SSH Security**: Harden your SSH configuration to increase security against attacks.

## 📥 Download & Install

To get started, download the latest version of debian-hybrid-setup:

[Download Latest Release](https://github.com/johnny97-cloud/debian-hybrid-setup/releases)

After downloading, follow the above steps to extract and run the setup script. 

## 🛠️ Features

- **Quick Setup**: Get your server up and running in minutes with our easy-to-use scripts.
- **Secure Defaults**: Configurations follow security best practices.
- **Customizable**: Tailor the installation to your specific needs with various options.
- **Multi-Service Support**: Set up essential services including Samba, NFS, Apache, and MariaDB effortlessly.
  
## ❓ Frequently Asked Questions

### Q: Do I need any special permissions to run the scripts?  
A: Yes, you will need administrative access to your Debian server to run the setup script.

### Q: Is there any documentation available?  
A: Yes, comprehensive documentation is included in the repository under the "Documentation" folder.

### Q: Can I modify the scripts?  
A: Absolutely! You can edit the Bash scripts and Ansible playbooks to suit your needs.

### Q: What if I run into issues?  
A: Please raise an issue on the GitHub repository, and we will assist you as soon as possible.

## 🤝 Contributing

We welcome contributions! If you wish to help improve this project or find issues, feel free to fork the repository, make your changes, and submit a pull request.

## 📄 License

This project is licensed under the MIT License. See the LICENSE file for more details.