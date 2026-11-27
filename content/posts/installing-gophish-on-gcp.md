---
title: "Installing Gophish on Google Cloud Platform"
date: 2024-07-19T00:00:00+00:00
draft: false
description: "Deploy the open-source Gophish framework on a Google Compute Engine VM to run phishing simulations and security awareness training."
summary: "Deploy the open-source Gophish framework on a Google Compute Engine VM to run phishing simulations and security awareness training."
categories: ["Security"]
tags: ["cybersecurity", "gophish", "phishing", "google cloud platform"]
showToc: true
TocOpen: false
cover:
  image: "/images/gophish-7.jpg"
  alt: "Gophish admin console"
---

**Gophish** is an open-source framework for running phishing simulations. It helps organizations measure and improve security awareness. This guide deploys it on Google Cloud Platform (GCP).

---

## What is Gophish?

Gophish is designed to make creating and managing phishing campaigns straightforward, so teams can simulate real-world attacks in a controlled way.

>- **Free and Open-Source:** No hidden fees – it's entirely free to use!
>- **Easy Installation:** Gophish is written in Go and comes as a compiled binary, which means you can simply download and run it. No dependencies, no hassle.
>- **Great for Security Awareness:** Perfect for small businesses and teams looking to test and enhance their cybersecurity defenses.

---

## Deploying Gophish on Google Cloud Platform (GCP)

The steps below cover the VM, the Gophish configuration, the firewall rules, and the first login.

### Step 1: Create a Google Compute Engine Instance

First, you’ll need a virtual machine (VM) on GCP. Follow these steps:

1. Log into your **[GCP Console.](https://console.cloud.google.com/)**
2. Create a new Google Compute Engine instance.
3. Choose the **N1 machine type** and leave the rest of the settings as default.

    ![Gophish setup step](/images/gophish-1.jpg)

    ![Gophish setup step](/images/gophish-2.jpg)

That’s it! You’ve got your VM set up and ready to go.

---

### Step 2: SSH into Your VM

Now, it’s time to connect to your VM using SSH. From the GCP console, click on **SSH** to get terminal access. Once you're in, run the following commands:


{{< highlight bash >}}

tomi_mulhartono@test-gophish:~$ sudo adduser -c "Gophish" gophish
tomi_mulhartono@test-gophish:~$ sudo su - gophish
tomi_mulhartono@test-gophish:~$ curl -L https://github.com/gophish/gophish/releases/download/v0.11.0/gophish-v0.11.0-linux-64bit.zip -o gophish-v0.11.0-linux-64bit.zip
tomi_mulhartono@test-gophish:~$ mkdir gophish-v0.11.0
tomi_mulhartono@test-gophish:~$ cd gophish-v0.11.0
tomi_mulhartono@test-gophish:~$ sudo apt-get install unzip
tomi_mulhartono@test-gophish:~$ unzip ../gophish-v0.11.0-linux-64bit.zip
tomi_mulhartono@test-gophish:~$ rm ../gophish-v0.11.0-linux-64bit.zip

{{< /highlight >}}

Explanation:

- We created a user called **"gophish"** to keep things organized.
- Downloaded the latest **Gophish zip file** from GitHub.
- Unzipped the file and cleaned up the download.

---

### Step 3: Configuring Gophish
Once Gophish is unzipped, you’ll find a file called **config.json**. This is where we configure the important settings for your phishing campaigns.

- **admin_server:** This is the server for the admin console. Change the address from `127.0.0.1:3333` to `0.0.0.0:3333` so it’s accessible externally.
- **phish_server:** This is where the phishing landing pages live. Change the address from `0.0.0.0:80` to `0.0.0.0:5555` to avoid using privileged ports.

    ![Gophish setup step](/images/gophish-3.jpg)

    ![Gophish setup step](/images/gophish-4.jpg)

---

### Step 4: Set Up Firewall Rules in GCP

To make sure your Gophish instance is accessible, you need to add firewall rules. Here’s how:

1. Go to the **[GCP Console.](https://console.cloud.google.com/)**
2. From the left menu, select **VPC Network** and then **Firewall rules**.
3. Click **Create Firewall Rule**.
4. Create a new rule that allow traffic on ports **3333** and **5555**.

    ![Gophish setup step](/images/gophish-5.jpg)

---

### Step 5: Start Gophish
You’re almost there! To start Gophish, run this command:

{{< highlight bash >}}

tomi_mulhartono@test-gophish:~/gophish-v0.11.0$ sudo ./gophish

{{< /highlight >}}

![Gophish setup step](/images/gophish-6.jpg)

---

### Step 6: Access the Admin Console

Now, you can access the Gophish admin console by navigating to: `https://<YOUR_VM_IP>:3333`. 

![Gophish setup step](/images/gophish-7.jpg)

Log in using the credentials provided in your SSH terminal when you started Gophish. You’ll be asked to change the default password on your first login for added security.

---

## Inside the Admin Console

Once you’re logged in, the Gophish dashboard will show you a clean overview of your phishing campaigns. Here's what you'll find:
- **Dashboard:** See stats and performance of all your campaigns.
- **Campaigns:** Create new phishing campaigns targeting different teams or departments.
- **Users and Groups:** Add and organize users by email, and import them from CSV files.
- **Email Templates:** Design and manage email templates for your phishing campaigns.
- **Landing Pages:** Build and track the landing pages where your targets will land.
- **Sending Profiles:** Configure the sender details for your phishing emails.

    ![Gophish setup step](/images/gophish-8.jpg)

---

## Conclusion
Gophish is now running on GCP. Before launching a campaign, configure a sending profile, landing page, and email template, and make sure you have written authorization from the organization you are testing.
