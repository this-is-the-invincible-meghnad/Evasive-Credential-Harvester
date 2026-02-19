# Evasive Credential Harvester

## Overview
This tool demonstrates advanced defense evasion during social engineering engagements. It utilizes Shannon Entropy analysis to mathematically differentiate between human targets and automated security scanners in real-time. 

Standard phishing portals are easily flagged by blue teams and security bots submitting randomly generated passwords. This engine calculates the entropy of the submitted string to drop automated connections and harvest only genuine human input.

## Core Mechanism
The system evaluates the randomness of incoming payload strings.
* **High Entropy (> 4.2):** Flags the input as a bot, password manager, or security scanner. The server evades detection by serving a 404 error, protecting the infrastructure.
* **Low/Mid Entropy (< 4.2):** Identifies human typing patterns, logs the credentials locally, and seamlessly redirects the target to the legitimate service.

## Installation
Clone the repository and install the required dependencies:
```bash
git clone [https://github.com/this-is-the-invincible-meghnad/Evasive-Credential-Harvester.git](https://github.com/this-is-the-invincible-meghnad/Evasive-Credential-Harvester.git)
cd Evasive-Credential-Harvester
pip install -r requirements.txt
```
## Execution 
initialize the tracking server:
```bash
python evasive_harvester.py
```
