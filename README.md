# LinkedIn Post Approval Workflow (n8n)

An automated, multi-agent n8n workflow that generates, reviews, scores, and routes LinkedIn posts for human-in-the-loop (HITL) email approval before logging approved content into Google Sheets.

---

## 📋 Overview

This workflow streamlines LinkedIn content creation by combining two specialized AI Agents powered by OpenAI (`gpt-4.1-mini`) with a Gmail human-approval gate:

1. **Form Submission:** Captures a post topic via an n8n web form and generates a unique session ID.
2. **Content Generation (`Content Writer` Agent):** Drafts an engaging LinkedIn post based on the submitted topic.
3. **Quality Assurance & Human Approval (`Reviewer Agent` Tool):**
   - Evaluates and refines the draft across 7 editorial criteria.
   - Calculates a quality score out of `100`.
   - Sends an approval email via Gmail (`Send and Wait`) containing the score, review summary, improvements made, and final post.
   - Waits for the recipient to click **Approve** or **Decline**.
4. **Conditional Logging (`If` & `Google Sheets`):** If approved (`approved === true`), appends the topic, final post content, and submission timestamp to a Google Sheet.

---

## 🏗️ Architecture & Workflow Nodes

| Node Name | Node Type | Description |
| :--- | :--- | :--- |
| **On form submission** | `Form Trigger` | Entry point. Collects `Topic` and generates a hidden `uniqueID` (`$today.toMillis()`) to isolate agent memory per submission. |
| **Content Writer** | `AI Agent` | Primary orchestrator agent. Writes the initial draft, invokes the `Reviewer Agent` tool, and returns a strict JSON payload. |
| **OpenAI Chat Model** | `OpenAI Chat Model` | Provides LLM reasoning (`gpt-4.1-mini`) for the `Content Writer` agent. |
| **Simple Memory** | `Window Buffer Memory` | Maintains conversational context for the `Content Writer` keyed by `uniqueID`. |
| **Structured Output Parser1** | `Structured Output Parser` | Enforces JSON schema (`approved`, `score`, `post`) on the `Content Writer` output. |
| **Reviewer Agent** | `AI Agent Tool` | Sub-agent called by the `Content Writer`. Edits the post, scores it (0–100), triggers the Gmail approval tool, and parses the human response. |
| **OpenAI Chat Model1** | `OpenAI Chat Model` | Provides LLM reasoning (`gpt-4.1-mini`) for the `Reviewer Agent`. |
| **Simple Memory1** | `Window Buffer Memory` | Maintains session state for the `Reviewer Agent` keyed by `uniqueID`. |
| **Structured Output Parser** | `Structured Output Parser` | Enforces JSON schema (`approved`, `score`, `post`) on the `Reviewer Agent` output. |
| **Send message and wait for response in Gmail** | `Gmail Tool` | Sends an interactive double-approval email (`sendAndWait`) and pauses execution until the reviewer responds. |
| **If** | `If` | Checks whether `$json.output.approved` strictly equals `true`. |
| **Append row in sheet** | `Google Sheets` | Logs approved posts (`Topic`, `Content`, `Submitted Time`) into `linkedIn_Content` (`Sheet1`). |

---

## 📊 Quality Scoring Rubric

The **Reviewer Agent** evaluates and refines every draft using a 100-point rubric before sending the approval email:

* **Content Relevance & Accuracy:** 20 points
* **Grammar & Spelling:** 15 points
* **Professional Tone:** 15 points
* **Clarity & Readability:** 15 points
* **Opening Hook:** 15 points
* **Audience Engagement:** 10 points
* **Hashtags & Call to Action (CTA):** 10 points

---

## ⚙️ Prerequisites & Setup

### 1. Required Credentials
Configure the following credentials in your n8n instance before activating the workflow:
* **OpenAI API:** Connected to `OpenAI Chat Model` and `OpenAI Chat Model1`.
* **Gmail OAuth2:** Connected to `Send message and wait for response in Gmail`.
* **Google Sheets OAuth2:** Connected to `Append row in sheet`.

### 2. Google Sheets Configuration
Create a Google Sheet (default name: `linkedIn_Content`) with a tab named `Sheet1` containing the following column headers in Row 1:
* `Topic`
* `Content`
* `Submitted Time`

Update the **Document** and **Sheet** dropdowns in the **Append row in sheet** node to point to your spreadsheet.

### 3. Reviewer Email Configuration
Open the **Send message and wait for response in Gmail** node and update the **To** (`sendTo`) field from the default address to your designated content approver's email address.

### 4. Activate the Workflow
Toggle the workflow to **Active** in n8n so that the **Form Trigger** production URL and the **Gmail Send & Wait** resume webhooks remain active while waiting for human approval.

---

## 🚀 Usage

1. Open the **Production URL** from the **On form submission** node.
2. Enter your desired **Topic** (e.g., *"The impact of AI agents on modern DevOps workflows"*) and submit the form.
3. Check the approver's Gmail inbox for an email titled **`LinkedIn Post - Approval Required`**.
4. Review the **Quality Score**, **Review Summary**, **Improvements Made**, and **Final LinkedIn Post**.
5. Click **Approve** or **Decline** in the email:
   * **Approve:** The workflow resumes and appends the post to your Google Sheet.
   * **Decline:** The workflow finishes without logging the post (`"post": "Not Applicable"`).

---

## 🔧 Troubleshooting & Notes

* **Memory Key Consistency:** Ensure `Simple Memory1` receives `uniqueID` in its input context or uses `={{ $('On form submission').item.json.uniqueID }}` if sub-agent tool inputs omit the field.
* **Webhook Accessibility:** Because the Gmail `sendAndWait` operation relies on callback webhooks, your n8n instance must be reachable over HTTPS (via n8n Cloud, a reverse proxy, or a tunnel).