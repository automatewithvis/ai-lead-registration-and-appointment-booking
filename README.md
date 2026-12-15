# 🏡 Real Estate Lead Management & Appointment Booking Automation

An automated real estate lead management and appointment booking system built with **n8n, Tally.so, HubSpot CRM, Gmail, Cal.com, and Google Calendar.**

**The system automatically captures real estate leads, stores their information in HubSpot, sends consultation booking invitations, and updates CRM records when appointments are booked.**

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

## ✨ Overview

This project is an **automated real estate lead management and appointment booking system** built with n8n.

It automates the process of collecting property inquiries, managing potential clients in HubSpot CRM, and scheduling consultations through Cal.com.

The system consists of two interconnected workflows:

**Workflow 1 – Lead Capture & Booking Invitation**

Automatically collects potential client information through a Tally form, creates or updates their contact record in HubSpot CRM, and sends an email containing a Cal.com booking link through Gmail.

**Workflow 2 – Appointment Booking & CRM Update**

When a client books a consultation through Cal.com, the system receives the booking event, searches for the existing HubSpot contact using the attendee's email address, and updates the contact with appointment details.

Cal.com is also connected to Google Calendar to create the calendar event and send the meeting invitation.

### 🎯 What It Can Do

- 📝 Collect real estate inquiries through Tally forms.
- 📥 Automatically receive form submissions using n8n.
- 🔍 Search for existing contacts in HubSpot CRM.
- 👤 Create or update contact records automatically.
- 📧 Send consultation booking links through Gmail.
- 📅 Allow clients to schedule appointments using Cal.com.
- 🔔 Detect new appointment bookings automatically.
- 🔄 Update existing HubSpot contacts with booking information.
- 📆 Synchronize appointments with Google Calendar.
- ⚡ Automate the complete lead-to-appointment process.

---

## 🏗️ Architecture

The project contains two separate but connected n8n workflows.

### Complete Automation Architecture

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
