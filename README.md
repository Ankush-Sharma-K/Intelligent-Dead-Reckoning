# BharatAssist---AI-Powered-Personal-Administration-Assistant

## Problem Statement

Managing bills, challans, and other important documents can be difficult. Users may forget what a document is, its deadline, or when it needs to be paid/filed.

**BharatAssist** is a Deep Learning-based personal assistant that takes a photo of a document, understands and categorizes it, extracts its important information, identifies the deadline, and reminds the user before it expires.

## Goal

Build a system that follows this flow:

```text
Photo of Document
       ↓
Image Processing / OCR
       ↓
Document Understanding
       ↓
Classification
       ↓
Extract Important Information
       ↓
Find Last Date / Deadline
       ↓
Create Calendar Event
       ↓
Notify User Before Deadline
```

## Document Categories

Initially support:

* Electricity Bill
* Water Bill
* Other Utility Bills
* Traffic Challan
* Other important documents (later)

## Roadmap

### Phase 1 — Learn the Basics

Learn:

* Python
* NumPy & Pandas
* Basic Deep Learning
* CNN basics
* Image Processing
* OCR
* Git & GitHub

### Phase 2 — Collect & Prepare Data

Collect sample images of bills and challans.

Then:

* Organize the images
* Label each document category
* Resize/clean images
* Create training and testing datasets

### Phase 3 — Document Classification

Train a Deep Learning model to identify:

```text
Image → Electricity Bill
      → Water Bill
      → Challan
      → Other
```

Start with a simple CNN or transfer learning model.

### Phase 4 — Information Extraction

Use OCR and document processing to extract:

* Document type
* Bill/challan number
* Amount
* Due date / last date
* Other useful information

### Phase 5 — Calendar & Notification

After finding the deadline:

```text
Due Date
   ↓
Create Calendar Event
   ↓
Set Reminder
   ↓
Notify User
```

### Phase 6 — Integrate

Combine everything into one application:

```text
Upload / Capture Photo
        ↓
Classify
        ↓
Extract Information
        ↓
Find Deadline
        ↓
Calendar Event
        ↓
Reminder
```

## Team Division

| Member   | Responsibility                                 |
| -------- | ---------------------------------------------- |
| Member 1 | Dataset + Image Processing + OCR               |
| Member 2 | Deep Learning + Document Classification        |
| Member 3 | Information Extraction + Calendar/Notification |
| Everyone | Integration, Testing & Documentation           |

## Project Structure

```text
BharatAssist/
│
├── README.md
├── requirements.txt
├── main.py
│
├── data/
├── src/
├── models/
├── results/
└── docs/
```

## First Task

Do not start by building the complete application.

First:

1. Collect sample bills and challans.
2. Learn basic OCR.
3. Learn image classification.
4. Prepare and label the dataset.
5. Build a simple document classifier.
6. Then work on information extraction and reminders.

## Working Principle

**Capture → Understand → Extract → Schedule → Remind**
