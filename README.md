# 🏡 Real Estate Lead Management & Appointment Booking Automation

An automated real estate lead management and appointment booking system built with **n8n, Tally.so, HubSpot CRM, Gmail, Cal.com, and Google Calendar**.

The system automatically captures real estate leads, stores their information in HubSpot, sends consultation booking invitations, and updates CRM records when appointments are booked.

![Workflow Screenshot](screen.jpg)

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automation-orange?logo=n8n" />
  <img src="https://img.shields.io/badge/Tally-Forms-purple" />
  <img src="https://img.shields.io/badge/HubSpot-CRM-orange?logo=hubspot" />
  <img src="https://img.shields.io/badge/Cal.com-Booking-black" />
  <img src="https://img.shields.io/badge/Gmail-Email-red?logo=gmail" />
  <img src="https://img.shields.io/badge/Google%20Calendar-Integration-blue?logo=googlecalendar" />
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [What It Can Do](#-what-it-can-do)
- [Architecture](#️-architecture)
- [Features](#-features)
- [Workflow Details](#-workflow-details)
- [Tech Stack](#️-tech-stack)
- [Project Screenshots](#-project-screenshots)
- [Setup Instructions](#️-setup-instructions)
- [Security](#-security)
- [Project Status](#-project-status)
- [Author](#-author)

---

## ✨ Overview

This project is an **automated real estate lead management and appointment booking system** built with n8n.

It automates the process of collecting property inquiries, managing potential clients in HubSpot CRM, and scheduling consultations through Cal.com.

The system consists of two interconnected workflows:

**Workflow 1 – Lead Capture & Booking Invitation**
Automatically collects potential client information through a Tally form, creates or updates their contact record in HubSpot CRM, and sends an email containing a Cal.com booking link through Gmail.

**Workflow 2 – Appointment Booking & CRM Update**
When a client books a consultation through Cal.com, the system receives the booking event, searches for the existing HubSpot contact using the attendee's email address, and updates the contact with appointment details. Cal.com is also connected to Google Calendar to create the calendar event and send the meeting invitation.

---

## 🎯 What It Can Do

- 📝 Collect real estate inquiries through Tally forms
- 📥 Automatically receive form submissions using n8n
- 🔍 Search for existing contacts in HubSpot CRM
- 👤 Create or update contact records automatically
- 📧 Send consultation booking links through Gmail
- 📅 Allow clients to schedule appointments using Cal.com
- 🔔 Detect new appointment bookings automatically
- 🔄 Update existing HubSpot contacts with booking information
- 📆 Synchronize appointments with Google Calendar
- ⚡ Automate the complete lead-to-appointment process

---

## 🏗️ Architecture

The project contains two separate but connected n8n workflows.

```mermaid
flowchart TD
    A[Tally Form Submission] --> B[Workflow 1: Lead Capture]
    B --> C[Edit Fields]
    C --> D[Search HubSpot Contact]
    D --> E[Create or Update Contact]
    E --> F[Gmail]
    F --> G[Send Cal.com Booking Link]

    G --> H[Client Books Appointment]
    H --> I[Cal.com]

    I --> J[Workflow 2: Booking Created Trigger]
    J --> K[Edit Fields]
    K --> L[Search HubSpot by Email]
    L --> M[Create or Update Contact]
    M --> N[Save Appointment Details in HubSpot]

    I --> O[Google Calendar]
    O --> P[Calendar Event and Invitation]
```

---

## 🚀 Features

### 📝 1. Automated Lead Collection
A Tally form collects information from potential real estate clients. When someone submits the form, the information is automatically sent to n8n and used to create or update the contact record in HubSpot CRM.

### 🔍 2. HubSpot CRM Integration
The workflow searches HubSpot CRM using the lead's email address to determine whether a contact already exists. It automatically:

- Searches for existing contacts
- Creates new contacts when necessary
- Updates existing contact records
- Stores lead information in one CRM platform

This helps prevent unnecessary duplicate contact creation.

### 📧 3. Automated Booking Invitation
After the lead information is saved in HubSpot, Gmail automatically sends an email to the client containing a Cal.com consultation booking link. The client can open the link, view available time slots, and select a suitable appointment time.

### 📅 4. Appointment Scheduling with Cal.com
Cal.com handles the consultation booking process. Clients can:

- Open the booking page
- Select an available date
- Choose an available time slot
- Enter their contact information
- Confirm their consultation

Once the appointment is confirmed, Cal.com generates a booking event.

### 🔄 5. Automatic HubSpot Booking Update
The second n8n workflow is triggered when Cal.com creates a new booking. The workflow:

1. Receives the booking information
2. Extracts the attendee's email address
3. Searches for the corresponding HubSpot contact
4. Creates or updates the contact record
5. Saves the appointment information

The HubSpot contact can store details such as:

- Appointment date
- Attendee phone number
- Meeting link

### 📆 6. Google Calendar Integration
Cal.com is connected to Google Calendar. When a client successfully books a consultation:

- A calendar event is created
- The appointment is synchronized with Google Calendar
- The meeting invitation is sent to the relevant participants

---

## 🔄 Workflow Details

### Workflow 1: Lead Capture & Booking Invitation

**Purpose:** Automatically capture real estate leads and send consultation booking invitations.

```text
Tally Trigger
     |
     v
Edit Fields
     |
     v
Search HubSpot Contact
     |
     v
Create or Update Contact
     |
     v
Gmail
     |
     v
Send Cal.com Booking Link
```

**Process:**

1. The client submits a Tally form.
2. n8n receives the form submission.
3. Edit Fields organizes the submitted information.
4. HubSpot searches for an existing contact.
5. The contact is created or updated.
6. Gmail sends the Cal.com booking link to the client.

### Workflow 2: Appointment Booking & CRM Update

**Purpose:** Automatically synchronize confirmed consultation details with HubSpot CRM.

```text
Cal.com Booking Created Trigger
          |
          v
      Edit Fields
          |
          v
Search HubSpot Contact by Email
          |
          v
  Create or Update Contact
          |
          v
Save Appointment Details
          |
          v
     HubSpot CRM
```

**Process:**

1. The client books a consultation through Cal.com.
2. Cal.com triggers the n8n workflow.
3. The booking information is extracted.
4. HubSpot searches for the contact using the attendee's email.
5. The existing contact is updated with appointment details.
6. Cal.com synchronizes the event with Google Calendar.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Tally.so | Real estate lead collection |
| HubSpot CRM | Contact and lead management |
| Gmail | Automated booking invitation emails |
| Cal.com | Appointment scheduling |
| Google Calendar | Calendar event synchronization |
| JavaScript | Data formatting and expressions |

---

## 📸 Project Screenshots

The following screenshots demonstrate the automation workflows and CRM integration.

### 1. Complete n8n Automation Workflows

![n8n Workflows](screen.jpg)

### 2. HubSpot CRM Contact with Appointment Details

![HubSpot Contact](hubspot.jpg)

---

## ⚙️ Setup Instructions

1. Import the exported n8n workflow JSON files into your n8n instance.
2. Connect your Tally account and configure the form submission trigger.
3. Connect HubSpot CRM and configure the contact search and create/update operations.
4. Connect Gmail and configure the booking invitation email.
5. Configure your Cal.com event type and booking URL.
6. Connect Cal.com to Google Calendar.
7. Configure the Cal.com booking-created trigger in the second workflow.
8. Test the automation by submitting a sample Tally form.
9. Open the booking link and schedule a test consultation.
10. Verify that the appointment details appear in HubSpot and Google Calendar.

---

## 🔐 Security

- Store API credentials securely using n8n credentials.
- Never upload API keys, passwords, or access tokens to GitHub.
- Avoid committing real customer information or private booking details.
- Use test data when demonstrating the automation publicly.

---

## 📌 Project Status

### ✅ Completed Features

- [x] Automated lead capture through Tally
- [x] HubSpot contact creation and updating
- [x] Automated Gmail booking invitations
- [x] Cal.com appointment scheduling
- [x] Automatic booking event detection
- [x] HubSpot appointment detail updates
- [x] Google Calendar synchronization

### 🔮 Potential Future Improvements

- [ ] Automated appointment reminders
- [ ] Appointment cancellation synchronization
- [ ] Appointment rescheduling synchronization
- [ ] Automated post-consultation follow-ups
- [ ] Additional lead management and reporting features

---

## 👨‍💻 Author

Developed as a real estate lead management and appointment booking automation project using n8n and integrated cloud services.
