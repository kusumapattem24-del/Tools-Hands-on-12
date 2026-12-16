# Lesson 5 Assessment

## Bolna.ai Integration (AI Voice Calling Automation)

## 1. Assessment Overview

This assessment evaluates your ability to design, build, test, document, and demonstrate a production-ready AI voice calling automation workflow using Bolna.ai, n8n (or an equivalent workflow automation platform), PostgreSQL, and Postman.

You will implement an Automated AI Appointment Reminder Pipeline that stores appointment information in a database, configures an AI voice agent, triggers outbound voice calls using the Bolna.ai REST API, receives call completion events through webhooks, processes structured AI extraction data inside n8n, and automatically updates appointment records in PostgreSQL based on the customer's response.

The workflow should securely authenticate using the Bolna.ai API Key, configure conversational voice agents with dynamic variables, perform AI-powered appointment confirmation, receive webhook notifications after each completed call, and demonstrate a complete end-to-end automation workflow.

The assessment is based on the Bolna.ai Requirement Document, Concept Guide, Implementation Plan, and Test Plan covered in this lesson.

## 2. Assessment Objective

Demonstrate your ability to build a complete AI Voice Calling Automation workflow that:

- Creates and configures a Bolna.ai developer account.
- Authenticates securely using a Bolna.ai API Key.
- Creates and configures an AI Voice Agent.
- Configures voice provider and system prompts.
- Uses dynamic variables (name, appointment time).
- Triggers outbound voice calls through the REST API.
- Configures webhook notifications for completed calls.
- Receives webhook events inside n8n.
- Processes structured AI extraction results.
- Updates appointment records in PostgreSQL.
- Stores call transcript and analytics.
- Tests, validates, and documents the complete automation workflow.

## 3. Prerequisites

Before starting this assessment, ensure that you have:

- Reviewed the Bolna.ai Requirement Document and Concept Guide.
- Completed the Bolna.ai Implementation Plan.
- Created a Bolna.ai developer account.
- Generated and securely stored a Bolna.ai API Key.
- Created an AI Voice Agent.
- Configured voice provider and language.
- Configured system prompts.
- Configured dynamic variables.
- Installed Postman for API testing.
- Installed and configured n8n (or an equivalent workflow automation platform).
- Configured PostgreSQL.
- Configured ngrok (or another public webhook URL).
- Created a public GitHub repository for project submission.

## 4. Assessment Tasks

### Exercise 1 – Configure the Bolna.ai Developer Environment

Configure the environment required for AI voice automation.

Verify that your implementation includes:

- Bolna.ai Developer Account
- Developer API Key
- AI Voice Agent
- Voice Provider Configuration
- Voice Model Selection
- System Prompt Configuration
- Dynamic Variables

Confirm API authentication by successfully accessing the account endpoint.

### Exercise 2 – Configure an AI Voice Agent

Create an outbound appointment reminder agent.

Your implementation should:

- Create a new AI Voice Agent.
- Configure the agent name.
- Select a voice provider.
- Select a voice model.
- Configure English language.
- Write the appointment reminder system prompt.
- Configure placeholders:

`{{name}}`

`{{appointment_time}}`

- Save the configuration.
- Record the Agent ID.

### Exercise 3 – Trigger an Outbound Voice Call

Verify API connectivity using Postman.

Your implementation should:

- Create a POST request.
- Use the endpoint:

`POST /v1/calls`

- Authenticate using the Bolna.ai API Key.
- Configure the required HTTP headers.
- Pass recipient phone number.
- Pass Agent ID.
- Pass custom variables.
- Trigger the outbound call.
- Verify that the API returns a successful queued call.
- Confirm that the phone call is received successfully.

### Exercise 4 – Configure Webhook Integration

Configure Bolna.ai to notify your automation workflow after the call completes.

Your implementation should:

- Create an n8n Webhook Trigger.
- Expose the workflow using ngrok.
- Register the Production Webhook URL in Bolna.ai.
- Configure the webhook event for Call Completed.
- Complete the phone call.
- Verify that the webhook payload is successfully received inside n8n.

### Exercise 5 – Build the n8n Appointment Processing Workflow

Create an automation workflow that processes completed AI calls.

Your implementation should:

Receive the webhook payload.

Extract:

- Customer Phone Number
- Call Status
- Conversation Duration
- Call Transcript
- Call Summary
- Appointment Confirmation
- Total Call Cost

Use an IF Node to evaluate whether the appointment was confirmed.

If confirmed: Update PostgreSQL appointment status to Confirmed

If not confirmed: Update PostgreSQL appointment status to Cancelled or Follow-Up

Verify successful workflow execution inside n8n.

### Exercise 6 – Configure PostgreSQL Synchronization

Configure PostgreSQL to synchronize appointment records.

Your implementation should:

- Create the appointments table.
- Store appointment information.
- Match records using the customer's phone number.
- Update appointment status.
- Update call summary.
- Update transcript.
- Update call duration.
- Update total call cost.
- Verify successful database updates after every completed call.

### Exercise 7 – Perform End-to-End Integration Verification

Validate the complete AI appointment reminder workflow.

Your implementation should:

- Trigger an outbound voice call through the REST API.
- Answer the phone call.
- Confirm or cancel the appointment.
- Verify webhook delivery.
- Verify AI extraction results.
- Verify IF node execution.
- Verify PostgreSQL updates.
- Review n8n execution logs.
- Verify transcript storage.
- Document the complete workflow execution.

## 5. Practical Assessment Checklist

- [ ] Configured Bolna.ai developer account
- [ ] Generated and verified API Key
- [ ] Created AI Voice Agent
- [ ] Configured voice provider
- [ ] Configured system prompt
- [ ] Configured dynamic variables
- [ ] Successfully authenticated with Bolna.ai
- [ ] Triggered outbound call through REST API
- [ ] Received phone call successfully
- [ ] Configured webhook integration
- [ ] Successfully received webhook in n8n
- [ ] Processed AI extraction data
- [ ] Configured IF node
- [ ] Updated PostgreSQL successfully
- [ ] Successfully tested complete workflow
- [ ] Documented workflow
- [ ] Prepared GitHub repository
- [ ] Recorded demonstration video

## 6. Assessment Success Criteria

To successfully complete this assessment, your solution must:

- Successfully authenticate every Bolna.ai API request.
- Configure a functional AI Voice Agent.
- Trigger outbound calls through the REST API.
- Successfully personalize conversations using dynamic variables.
- Receive webhook notifications after completed calls.
- Process webhook payloads inside n8n.
- Correctly evaluate appointment confirmation using structured extraction data.
- Update PostgreSQL records automatically.
- Demonstrate successful end-to-end workflow execution.
- Document the complete implementation.

## 7. Required Deliverables

| Deliverable | Required |
| --- | --- |
| Loom/YouTube Demonstration Video | Mandatory |
| Public GitHub Repository | Mandatory |
| Workflow Documentation (README) | Mandatory |
| Description / Additional Comments | Recommended |
| Postman Collection | Recommended |
| n8n Workflow Export | Recommended |
| PostgreSQL Database Screenshot | Recommended |
| Sample Webhook Payload (JSON) | Recommended |
| Supporting Documents (JSON/PDF if applicable) | Optional |

## 8. Submission Guidelines

After completing the assessment, submit the following through the LMS.

A Loom or YouTube video demonstrating:

- Bolna.ai account configuration
- API Key generation
- Voice Agent creation
- Voice provider configuration
- System prompt configuration
- Dynamic variables configuration
- REST API execution using Postman
- Outbound AI phone call
- Webhook configuration
- Webhook execution inside n8n
- IF node execution
- PostgreSQL update
- Successful end-to-end workflow execution

A public GitHub repository containing:

- n8n workflow export(s)
- Postman collection
- README with setup instructions
- Environment variable configuration
- PostgreSQL schema or SQL script
- Sample webhook payload
- Workflow documentation

In the Description field, mention:

- Challenges encountered
- How they were resolved
- Assumptions made
- Known limitations
- Additional features implemented

## 9. Final Submission Checklist

- [ ] Completed all assessment exercises
- [ ] Verified API authentication
- [ ] Verified AI Voice Agent configuration
- [ ] Verified outbound call execution
- [ ] Verified webhook execution
- [ ] Verified AI extraction results
- [ ] Verified PostgreSQL integration
- [ ] Verified end-to-end workflow execution
- [ ] Successfully tested the complete solution
- [ ] Pushed latest project to GitHub
- [ ] Verified GitHub repository is public
- [ ] Uploaded Loom/YouTube demonstration video
- [ ] Added project documentation
- [ ] Reviewed all deliverables before submission

## 10. Important Note

Before clicking Submit in the LMS, ensure that you have provided:

- A Loom or YouTube video demonstrating the complete AI Appointment Reminder Automation Pipeline, including Bolna.ai account configuration, API key generation, AI Voice Agent creation, voice provider setup, system prompt configuration, dynamic variable mapping, REST API execution, outbound phone call, webhook integration, n8n workflow execution, PostgreSQL synchronization, AI extraction processing, and successful end-to-end automation.
- A public GitHub repository containing the n8n workflow export(s), Postman collection, README, setup instructions, environment variable configuration, PostgreSQL schema or SQL script, sample webhook payloads, API request examples, and complete workflow documentation.
- Additional comments describing any challenges encountered, how they were resolved, assumptions made, known limitations, or enhancements implemented throughout the project.
