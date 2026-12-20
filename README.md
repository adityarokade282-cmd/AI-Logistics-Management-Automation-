# 🚚 AI Logistics Management Automation

An automated logistics management workflow built using **n8n, Google Sheets, Gmail, and JavaScript** to manage shipment details, monitor delivery status, detect delayed shipments, and send automatic email notifications.

## 📌 Project Overview

AI Logistics Management Automation helps simplify shipment tracking and customer communication.

The workflow automatically checks delivery dates and determines whether a shipment is delayed or on time.

Based on the result, it follows two different automation paths.

## ✨ Key Features

- 📦 Shipment Details Management
- 📅 Automatic Delivery Status Calculation
- 🚨 Delayed Shipment Detection
- 🔀 Conditional IF Logic
- 📊 Google Sheets Integration
- 📧 Automated Gmail Notifications
- ✅ Normal Shipment Updates
- ⚠️ Delivery Delay Alerts

## 🛠️ Technologies Used

| Technology    | Purpose                      |
| ------------- | ---------------------------- |
| n8n           | Workflow Automation          |
| Google Sheets | Shipment Data Storage        |
| Gmail         | Customer Email Notifications |
| JavaScript    | Delivery Status Calculation  |

## 🔄 Workflow Architecture

```text
Manual Trigger
      |
      v
Shipment Details
      |
      v
Calculate Delivery Status
      |
      v
Is Shipment Delayed?
      |
      |-------------------|
      |                   |
     TRUE                FALSE
      |                   |
      v                   v
Prepare Delay Alert   Prepare Normal Update
      |                   |
      v                   v
Google Sheets         Google Sheets
      |                   |
      v                   v
Gmail Delay Alert     Gmail Status Update
```

## ⚙️ How It Works

### 1. Shipment Details

Receives shipment information, including:

- Shipment ID
- Customer Name
- Customer Email
- Origin
- Destination
- Expected Delivery Date
- Shipment Status
- Courier Partner

### 2. Delivery Status Calculation

JavaScript calculates the delivery status by comparing the expected delivery date with the current date.

### 3. Conditional Decision Making

**TRUE Branch – Delayed Shipment**

- Identifies delayed shipments.
- Prepares a delay alert.
- Saves shipment details in Google Sheets.
- Sends a Gmail delay notification.

**FALSE Branch – Normal Shipment**

- Prepares a normal shipment update.
- Saves shipment details in Google Sheets.
- Sends a Gmail status notification.

## 🧪 Testing

Both workflow branches were successfully tested.

| Test Case        | Expected Result       | Status   |
| ---------------- | --------------------- | -------- |
| Delayed Shipment | Delay Alert Email     | ✅ Passed |
| Normal Shipment  | Status Update Email   | ✅ Passed |
| Google Sheets    | Shipment Record Saved | ✅ Passed |
| Gmail            | Email Sent            | ✅ Passed |

## 🚀 Setup Instructions

1. Install or open n8n.
2. Import the workflow JSON file.
3. Connect your Google Sheets account.
4. Configure your Gmail credentials.
5. Select your Google Sheets document.
6. Update the shipment details.
7. Execute the workflow.
8. Verify Google Sheets records and Gmail notifications.

## 🔐 Security

- Never share Gmail credentials.
- Never upload API keys or private credentials.
- Use your own Google Sheets and Gmail accounts.
- Keep sensitive customer information secure.

## 🎯 Learning Outcomes

Through this project, I learned:

- Building practical automation workflows.
- Implementing IF conditions.
- Working with JavaScript in n8n.
- Integrating Google Sheets and Gmail.
- Creating automated email notifications.
- Testing multiple workflow branches.

## 📌 Project Information

**Project Name:** AI Logistics Management Automation

**Category:** AI & Workflow Automation

**Platform:** n8n

**Project Type:** Personal Portfolio Project

**Status:** Completed ✅

---

## 👨‍💻 Author

**Aditya Rokade**

AI Automation Learner | No-Code Developer | Founder

🔗 LinkedIn: [https://www.linkedin.com/in/aditya-rokade-296bb2314/](https://www.linkedin.com/in/aditya-rokade-296bb2314/)

---

⭐ If you find this project interesting, feel free to connect with me on LinkedIn!
