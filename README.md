# Meeting→Notes&Proposal-Automation

Automate the creation of meeting notes and professional business proposals using AI and Google Drive. This workflow generates structured meeting summaries and tailored cooperation proposals as Google Docs and automatically prepares them for email distribution. 

---

## Overview

This n8n workflow allows teams to automatically process meeting transcripts or notes uploaded to a designated Google Drive folder. The AI engine extracts key information, generates a professional meeting summary, creates a tailored business proposal and prepares documents for email distribution.

---

## Features

- Monitors a specific Google Drive folder for new meeting files.  
- Extracts meeting metadata: title and participant emails.  
- Generates detailed **meeting summaries** with participants, key actions, decisions, topics and next steps.  
- Creates **cooperation proposals** tailored to the meeting discussion, including executive summary, client challenges, proposed solution, ROI and next steps.  
- Generates output as **Google Docs**.  
- Prepares documents for easy sharing via email.  
- Fully automated workflow in n8n.

---

## How It Works

1. **Input File Received**  
   - A transcript or meeting note file is manually uploaded to the designated Google Drive folder.  

2. **Extract Meeting Metadata**  
   - AI extracts the meeting title and participant email addresses from the uploaded file.  

3. **Convert File to Text**  
   - The file content is converted to plain text for processing by AI.  

4. **Meeting Summary Generation**  
   - AI generates a structured summary including participants, discussion points, key actions, decisions and next steps.  

5. **Cooperation Proposal Generation**  
   - AI creates a professional business proposal based on the meeting summary.  

6. **Google Docs Creation**  
   - Two documents are created in Google Drive:  
     - **Meeting Notes** (summary)  
     - **Cooperation Proposal**  

7. **Insert AI Content**  
   - The generated summaries and proposal text are inserted into their respective Google Docs.  

8. **Prepare for Email**  
   - Documents are downloaded and prepared as binary files for easy attachment in emails.  

9. **Merge and Send**  
   - Meeting notes and proposal are combined and sent via Gmail with a subject line reflecting the meeting title.

---

## Workflow Structure

- **Google Drive Trigger** - Monitors a specific Google Drive folder and triggers the workflow whenever a new file is created. 
- **Extract Meeting Metadata** - Uses AI to extract the meeting title and participant email addresses from the text.
- **Download Meeting File** - Downloads the newly added Google Drive file and converts it to plain text format.
- **Convert File to Text** - Extracts raw text content from the downloaded file so it can be processed by AI nodes.
- **Meeting Summary (AI)** - Creates a detailed meeting summary following a structured format: participants, summary, key actions, decisions, discussed topics, and next steps.
- **Cooperation Proposal (AI)** - Creates a personalized business proposal based on the meeting summary.
- **Create Proposal Doc** - Creates a new Google Docs document for the cooperation proposal.
- **Create Meeting Notes Doc** -  Creates a new Google Docs file that will store AI-generated meeting notes.
- **Insert Meeting Summary** - Inserts the generated meeting summary into the meeting notes document.
- **Insert Proposal Text** - Inserts the AI-generated proposal text into the proposal document.
- **Export Proposal Document** - Downloads the complete proposal document as a binary file.
- **Export Meeting Notes** - Downloads the completed meeting notes document as a binary file.
- **Prepare Proposal Binary** - Assigns the downloaded proposal file to workflow data as cooperationProposal.
- **Prepare Meeting Notes Binary** - Assigns the downloaded file to the workflow data as meetingNotes.
- **Merge Docs for Email** - Combines the binary files of both documents into a single payload for the email node.
- **Send Meeting Notes & Proposal** - Sends an email containing links to the meeting notes and proposal. Includes the extracted meeting title in the subject line.
- **Google Gemini Chat Model** - Provides the LLM backend used by multiple nodes.

---

## Screenshots

- Workflow overview:  
![Workflow](assets/meeting-notes-workflow.png)  

- Generated email preview:  
![Email](assets/email.png)  