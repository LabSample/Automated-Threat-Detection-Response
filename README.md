# Automated EDR & SOAR Threat Response Workflow

An integrated cybersecurity project designed to demonstrate a real-world workflow for detecting malicious activity on an endpoint and executing an automated remediation playbook. This system uses an Endpoint Detection and Response (EDR) tool to identify threats and a Security Orchestration, Automation, and Response (SOAR) platform to manage the incident, from alerting to remediation.

This project simulates the detection of the **LaZagne** password recovery tool on a Windows host and automates the response, including analyst notification and endpoint isolation.

## Features

This platform is a proof-of-concept demonstrating key Security Operations Center (SOC) capabilities:

  * **Real-Time Endpoint Monitoring:** Utilizes LimaCharlie's EDR agent on a Windows Virtual Machine to continuously monitor for suspicious process execution and system events.
  * **Advanced Threat Detection:** Implements a multi-layered Detection & Response (D\&R) rule in LimaCharlie to identify the LaZagne tool by its filename, command-line arguments, or file hash.
  * **Automated SOAR Playbook:** Leverages the Tines SOAR platform to receive alerts and orchestrate a multi-step incident response plan without manual intervention.
  * **Multi-Channel Alerting:** Instantly notifies security analysts of a critical detection via customized messages in **Slack** and detailed **email** alerts.
  * **Human-in-the-Loop Approval:** Incorporates a crucial decision point where an analyst is prompted to approve or deny critical response actions, preventing unwanted automated changes.
  * **Automated Endpoint Remediation:** Upon analyst approval, automatically triggers an API call to the EDR agent to **isolate the compromised host** from the network, containing the threat.

-----

## Tech Stack & Core Components

| Area | Technology | Purpose |
| :--- | :--- | :--- |
| **Endpoint Detection & Response (EDR)** | LimaCharlie | Agent-based monitoring, custom rule detection, and endpoint isolation. |
| **Security Automation (SOAR)** | Tines (Community Edition) | Ingesting alerts and orchestrating the response playbook ("Story"). |
| **Monitored Endpoint** | Windows Virtual Machine | The "victim" machine where the malicious activity occurs. |
| **Notifications & Alerting** | Slack & Email | Channels for communicating alerts and prompts to the security analyst. |

-----

## Workflow Architecture

The project follows a logical sequence from detection to remediation, involving several interconnected components.

1.  **Detection:** The **LaZagne.exe** password recovery tool is executed on the **Windows VM**. The **LimaCharlie EDR agent**, which is constantly monitoring process events, detects this activity based on a custom D\&R rule.
2.  **Alert Ingestion:** LimaCharlie immediately forwards the detection event data to a secure webhook endpoint managed by the **Tines SOAR platform**.
3.  **Playbook Execution:** The alert triggers a Tines "Story" (playbook), which begins executing a pre-defined sequence of actions.
4.  **Notification:** Tines sends formatted alert messages to a designated **Slack channel** and a security distribution **email** address with details about the compromised host and detected threat.
5.  **Analyst Approval:** The Tines playbook sends a prompt with "Approve" and "Deny" options to the Slack channel, asking the analyst if the host should be isolated.
6.  **Conditional Remediation:**
      * If the analyst **approves**, Tines proceeds to the final step.
      * If the analyst **denies**, the playbook terminates, and a log is created.
7.  **Host Isolation:** Upon approval, Tines makes a secure API call to the **LimaCharlie API**, instructing it to isolate the endpoint. LimaCharlie's agent then blocks all network connections on the host, except for communication with the LimaCharlie service itself.

-----

## Setup and Installation

Follow these steps to replicate the project environment.

### Prerequisites

  * **LimaCharlie Account:** A free account is sufficient.
  * **Tines Account:** A free Community Edition account.
  * **Slack Workspace:** A workspace where you can create a dedicated channel and install a Slack App.
  * **Windows Environment:** A Windows 10/11 Virtual Machine (e.g., in VirtualBox, VMware).
  * A copy of `LaZagne.exe` to trigger the detection.

### Step 1: Configure the Windows VM and LimaCharlie Agent

1.  In your LimaCharlie account, create a new installation key.
2.  On your Windows VM, download and install the LimaCharlie agent using the PowerShell command provided with your installation key.
3.  Ensure the new sensor appears as "Online" in your LimaCharlie sensor list.

### Step 2: Configure LimaCharlie Detection & Output

1.  **Create a D\&R Rule:** In LimaCharlie, navigate to `Detection & Response > Rules`. Create a new rule using the YAML below. This rule is robust as it detects LaZagne based on its filename, command line arguments, or file hash.

      * **Detection & Response Rule:**
        ```yaml
        name: Aditya - HackTool - Lazagne
        detect:
          events:
            - NEW_PROCESS
            - EXISTING_PROCESS
          op: and
          rules:
            - op: is windows
            - op: or
              rules:
                - case sensitive: false
                  op: ends with
                  path: event/FILE_PATH
                  value: LaZagne.exe
                - case sensitive: false
                  op: contains
                  path: event/COMMAND_LINE
                  value: LaZagne
                - case sensitive: false
                  op: is
                  path: event/HASH
                  value: ENTER_HASH
        response:
        - action: report
          metadata:
            author: MyDFIR
            description: TEST - Detects Lazagne Usage
            falsepositives:
              - ToTheMoon
            level: high
            tags:
              - attack.credential_access
        ```

    > **Note:** Remember to replace `ENTER_HASH` with the actual SHA256 hash of your `LaZagne.exe` file for the hash-based detection to work.

2.  **Create an Output:** Navigate to `Outputs` and create a new output configuration.

      * **Module:** `webhook`
      * **Webhook URL:** This will be provided by Tines in the next step.
      * **Events to send:** Select `detections`.

### Step 3: Configure Tines Playbook ("Story")

1.  **Create a Webhook:** In Tines, create a new story and drag a "Webhook" template onto the storyboard. This will generate a unique URL. Copy this URL and paste it into the LimaCharlie Output configuration.
2.  **Build the Story:**
      * Connect an "Event Transformation" template to the webhook to parse the incoming LimaCharlie alert.
      * Connect "Send to Slack" and "Send Email" templates to format and send the initial alert.
      * Use the "Prompt" template to create the interactive approval message in Slack.
      * Use "HTTP Request" templates to make API calls to LimaCharlie's `/isolate` and `/unisolate` endpoints, using your LimaCharlie Organization ID (OID) and API Key.

### Step 4: Configure Slack

1.  Create a new channel (e.g., `#security-alerts`).
2.  Create a new Slack App and generate a Bot Token.
3.  In Tines, add your Slack Bot Token to the Credentials to allow Tines to post messages.

-----

## Usage Guide

1.  **Trigger the Detection:** On your configured Windows VM, execute the `LaZagne.exe` file that your D\&R rule is designed to detect.
2.  **Observe the Alerts:** Within seconds, you should see a new alert message appear in your designated Slack channel and your email inbox.
3.  **Respond to the Prompt:** Click the "Approve" button within the interactive Slack message.
4.  **Verify Isolation:** In your LimaCharlie dashboard, navigate to the sensor list. The status of your Windows VM sensor should now show as **"Isolated"**.

-----

## Legal and Ethical Use

### Important Disclaimer

⚠️ This project and its components are intended for educational purposes and for use in legal, authorized security assessments only. The user is responsible for their own actions. **Do not use this tool or its principles on any system or application without explicit permission from the owner.**

### Responsible Usage Guidelines

  * Only perform tests on systems you own or have explicit written permission to assess.
  * Understand the functionality of the tools before using them.
  * Follow local laws and regulations regarding security testing.
  * Report vulnerabilities responsibly through proper disclosure channels.

-----

## Author

This project was created and documented by **Aditya Agarwal**.

  * **LinkedIn:** [linkedin.com/in/adityaagarwal05](https://www.google.com/search?q=https://linkedin.com/in/adityaagarwal05)
  * **GitHub:** [github.com/LabSample](https://www.google.com/search?q=https://github.com/LabSample)
