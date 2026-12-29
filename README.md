# Automated Meeting Notes & Action Tracker

An end-to-end **n8n** workflow powered by **Gemini 3.5 Flash-Lite** that transforms raw meeting transcripts into structured documentation, tracked action items, and a single multi-recipient HTML summary email.

---

## Overview

Taking meeting notes, extracting tasks, logging them into a tracker, and emailing everyone afterward is repetitive manual work. This 8-node automation replaces that entire process with a single web form submission.

### Key Features
- **Web Form Intake:** Captures meeting title, date, raw transcript, and comma-separated recipient emails.
- **AI Extraction:** Uses **Gemini 3.5 Flash-Lite** (`responseMimeType: "application/json"`) to generate structured JSON containing a summary, key discussion points, decisions, and action items (`task`, `assigned_to`, `deadline`).
- **Parallel Branching:** Splits after AI parsing so **Google Docs / Gmail** and **Google Sheets** run independently—ensuring **only 1 summary email** is sent to all recipients instead of duplicate emails per action item.
- **Automated Google Doc Report:** Creates and populates a formatted Google Doc in a designated Drive folder.
- **Action Item Tracking:** Splits out individual tasks and logs each row separately into Google Sheets with status set to **`Pending`**.
- **Multi-Recipient HTML Email:** Cleans, deduplicates, and formats comma-separated email addresses to send one clean HTML recap with a direct link to the Google Doc.

---

## Tech Stack
- **Orchestration:** n8n (self-hosted via Docker)
- **LLM / AI:** Google Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`)
- **Storage & Tracking:** Google Docs, Google Drive, Google Sheets
- **Delivery:** Gmail (OAuth2)
- **Data Processing:** Custom JavaScript (n8n Code node)

---

## Workflow Architecture (8 Nodes)

```text
[On form submission]
        │
        ▼
  [HTTP Request]  (Gemini 3.5 Flash-Lite API)
        │
        ▼
[Code in JavaScript]  (Parse JSON, clean/deduplicate emails, fallback date)
        │
        ├──────────────────────────────┐
        ▼                              ▼
[Create a document]              [Split Out]  (action_items)
        │                              │
        ▼                              ▼
[Update a document]           [Append row in sheet]  (Columns A–F, Status: Pending)
        │
        ▼
  [Send a message]  (Single HTML email to all recipients)
```

---

## Screenshots

# | Workflow Canvas | Intake Form |
| :---: | :---: |
| ![All-Green n8n Canvas](pictures/workflow-n8n.jpeg) | ![AI Meeting Notes Generator Form](pictures/intake_form.jpeg) |

# | Google Doc & Action Tracker Sheet | HTML Email Summary | Drive View |
| :---: | :---: |
| ![Google Doc](pictures/document.jpeg) | ![Google Sheet](pictures/document.jpeg) | | ![Drive View](pictures/drive_view.jpeg) |

# | HTML Email Summary |
| :---: | :---: |
| ![Received HTML Email](pictures/email_screenshot.jpeg) |

---

## Google Sheet Schema (`Meeting Action Tracker`)

Create a Google Sheet with the following exact headers in **Row 1 (Columns A–F)**:

| Column | Header | Source / Value |
| :---: | :--- | :--- |
| **A** | `Meeting Title` | Form / AI parsed output |
| **B** | `Meeting Date` | Form / fallback date (`Asia/Kolkata`) |
| **C** | `Task` | Extracted action item task |
| **D** | `Assigned To` | Extracted owner (`Unknown` if missing) |
| **E** | `Deadline` | Extracted deadline (`Unknown` if missing) |
| **F** | `Status` | Hard-coded to `Pending` |

---

## Setup & Installation

### 1. Prerequisites
- A running **n8n** instance (Docker/local or cloud)
- A **Google Gemini API key** (available on the free tier via Google AI Studio)
- A **Google Cloud** project with **Google Docs API**, **Google Drive API**, **Google Sheets API**, and **Gmail API** enabled, plus OAuth2 credentials configured in n8n.

### 2. Import the Workflow
1. Download `workflow.json` from this repository.
2. In n8n, open a new workflow, click **`⋮` → Import from File**, and select `workflow.json`.

### 3. Replace Placeholders & Reconnect Credentials
Update the following placeholders before running:
- **`HTTP Request` node:** Replace `YOUR_GEMINI_API_KEY` in the `x-goog-api-key` header with your real Gemini API key.
- **`Create a document` node:** Select your destination **Google Drive folder** (replacing `YOUR_GOOGLE_DRIVE_FOLDER_ID`) and connect your **Google Docs OAuth2** credential.
- **`Update a document` node:** Connect your **Google Docs OAuth2** credential.
- **`Append row in sheet` node:** Select your **`Meeting Action Tracker`** spreadsheet and `Sheet1` tab (replacing `YOUR_GOOGLE_SHEET_ID`), and connect your **Google Sheets OAuth2** credential.
- **`Send a message` node:** Connect your **Gmail OAuth2** credential.
- **`Code in JavaScript` node *(optional)*:** Update `'Asia/Kolkata'` in `todayIST` if you prefer a different fallback timezone.

### 4. Save, Publish, and Test
1. Click **Save**, then click **Publish** in the top-right corner of n8n.
2. Open the **On form submission** node, copy the **Production URL**, and submit a test meeting transcript with comma-separated recipient emails.

> **Note on Google Cloud Testing Mode:** If your Google Cloud OAuth consent screen is left in **Testing** mode (free, no verification required), Google typically expires OAuth tokens every 7 days. Reconnect via **Sign in with Google** inside n8n whenever prompted, or publish your OAuth app to **In production** to avoid weekly re-logins.

---

## Key Challenges Solved

- **Safe JSON Request Formatting:** Wrapped the Gemini prompt payload in `JSON.stringify()` inside the `HTTP Request` node so multi-line transcripts with quotes never break the API request body.
- **Strict Form Field Mapping:** Aligned lowercase **Custom Field Name** keys (`meeting_title`, `meeting_date`, `transcript`, `email`) between the Form Trigger, Gemini prompt, and JavaScript parser.
- **Preventing Duplicate Emails:** Used parallel branching after `Code in JavaScript` so `Split Out` only feeds Google Sheets while Gmail sends exactly **one** consolidated email per meeting.
- **Handling `.first()` vs. `.item` Across Branches:** Switched cross-node expressions to `.first()` so data from `Code in JavaScript` stays intact after `Split Out` splits action items into multiple items.
- **Multi-Recipient Email Parsing:** Normalized, validated, and deduplicated comma-, space-, or semicolon-separated email lists in JavaScript before passing them to Gmail.
- **Sheet Column Syncing:** Cleaned up stale column mappings inside `Append row in sheet` after deleting unused columns from the tracker.

---

## License

This project is open-source and available for personal and portfolio use under the [MIT License](LICENSE).
