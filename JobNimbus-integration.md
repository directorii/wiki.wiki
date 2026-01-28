# Directorii Integration Guide

Directorii offers two integrations you can set up:

- Creating and updating leads from Directorii to JobNimbus via Zapier
- Syncing lead statuses back from JobNimbus to Directorii via Zapier

---

## Creating and Updating Leads from Directorii to JobNimbus via Zapier

### Step 1: Create a New Zap

Open Zapier and click **Create Zap** to start building your automation.

<img width="422" height="331" src="https://github.com/user-attachments/assets/8eb8374b-a224-4c0b-bf4f-2841776216fd" />

---

### Step 2: Set Up the Webhook Trigger

1. Add a **Webhooks by Zapier** trigger step
2. Set the **Trigger Event** to **Catch Hook**
3. Copy the generated webhook URL
4. Paste this URL into the **Developers** tab in Directorii
5. Click **Send test message** to send a test event to Zapier
6. In Zapier, refresh the received records — you should see a test lead from "John Brown"

<img width="568" height="194" src="https://github.com/user-attachments/assets/55999b72-ab6e-4570-bee9-6aad2bc757fc" />
<img width="1165" height="642" src="https://github.com/user-attachments/assets/05ac6f62-512d-48bd-abf7-33089314f7ce" />
<img width="731" height="837" src="https://github.com/user-attachments/assets/3f88a6d7-57a8-4f50-8c17-7af8ef1ed7b3" />

---

### Step 3: Add a Delay Step

Add a **Delay by Zapier** step with the following settings:

- **Action Event:** Delay After Queue
- **Queue Title:** DirectoriiToCrmQueue
- **Time Delayed For:** 1
- **Time Unit:** Minutes

<img width="513" height="146" alt="Снимок экрана 2026-01-28 в 20 04 56" src="https://github.com/user-attachments/assets/d09dd5cb-c8c4-483a-9cec-56bad9212353" />

---

### Step 4: Create a Lookup Table

Create a Zapier Table to track which Directorii leads already exist in JobNimbus like in example. Then add a **Find Records** action step to search for existing records in this table.

<img width="504" height="142" src="https://github.com/user-attachments/assets/668ae730-032f-4f32-93b3-1ee2a0b9dffb" />
<img width="137" height="862" src="https://github.com/user-attachments/assets/e9099592-0c1d-4005-b749-4c198c046dd7" />

---

### Step 5: Add an Update Record Step

Add a **Zapier Tables** step with **Action Event** set to **Update Record**.

<img width="519" height="163" src="https://github.com/user-attachments/assets/b806386f-363c-4d18-907b-a3192111a614" />
<img width="185" height="948" src="https://github.com/user-attachments/assets/bb5506c8-98d4-4d31-97a9-4c0c714e01e5" />

---

### Step 6: Create a Paths Step

Add a **Paths** step to split the flow between creating new leads and updating existing ones in JobNimbus.

- **Path A (Create):** Condition — no matching record found in the lookup table
- **Path B (Update):** Condition — matching record exists in the lookup table

<img width="751" height="343" src="https://github.com/user-attachments/assets/8973beb0-1b23-4d13-b210-499ab4dff23b" />
<img width="342" height="643" src="https://github.com/user-attachments/assets/47e67c4b-0f54-43b8-898b-be914a25cbfb" />
<img width="346" height="638" src="https://github.com/user-attachments/assets/b792c6af-d50b-4b5c-b6d1-51c9403a4eb9" />

---

### Step 7: Add the JobNimbus Create Contact Step

In the **Create** path, add a **JobNimbus** step:

- Set **Action Event** to **Create Contact**
- Connect your JobNimbus account in the **Account** field
- Map the lead fields from Directorii to the corresponding JobNimbus contact fields

<img width="487" height="151" src="https://github.com/user-attachments/assets/8dac2a5c-7279-4572-89de-ff55c9c22ccb" />
<img width="245" height="664" src="https://github.com/user-attachments/assets/3b34e1af-aace-4302-b9fd-90d391f5da54" />

---

### Step 8: Add a Code Step

Add and configure a **Code by Zapier** step as in screenshot.

<img width="295" height="86" src="https://github.com/user-attachments/assets/8c5d71cb-3531-4133-b08b-070005fbb5fd" />
<img width="645" height="245" src="https://github.com/user-attachments/assets/8d4c9493-e41c-4c96-bd36-a606b034b4cf" />

---

### Step 9: Update the Table Record

Add another **Zapier Tables** step to update the lookup table with the new JobNimbus contact ID. This ensures future updates are routed correctly.

<img width="296" height="89" src="https://github.com/user-attachments/assets/e85deb0a-74f0-49cd-b2d9-832f99ee2b71" />
<img width="181" height="940" src="https://github.com/user-attachments/assets/e6d9a4f6-f6e4-427a-8644-bd294b2f58d3" />

### Step 10: Add the JobNimbus Update Contact Step

In the **Update** path, add a **JobNimbus** step:

- Set **Action Event** to **Update Contact**
- Use the JobNimbus Contact ID from the lookup table to identify which contact to update
- Map the updated fields from Directorii

<img width="341" height="102" src="https://github.com/user-attachments/assets/cf089ba8-21ed-40c3-8695-f0f1f7310442" />
<img width="122" height="778" src="https://github.com/user-attachments/assets/cff65e27-c8f1-4650-89db-53098412f7c7" />

---

### Step 11: Publish and Test

1. Turn on your Zap
2. Create a test lead in Directorii
3. Verify the lead appears in JobNimbus
4. Update the lead in Directorii and confirm the changes sync to JobNimbus

<img width="1418" height="1036" src="https://github.com/user-attachments/assets/b6388fa2-1d2c-4718-a0ca-e516805de4b1" />
<img width="201" height="66" src="https://github.com/user-attachments/assets/7f68c6e5-6731-42d2-9bff-3fce83a03762" />

## Syncing lead statuses back from JobNimbus to Directorii via Zapier

### Step 1: Create a New Zap

Open Zapier and click **Create Zap** to start building your automation.

<img width="422" height="331" src="https://github.com/user-attachments/assets/8eb8374b-a224-4c0b-bf4f-2841776216fd" />

---

### Step 2: Set Up the JobNimbus Trigger

Add a **JobNimbus** trigger step with the following settings:

- **Trigger Event:** Job Created, Modified or Deleted
- **Filter:** Modified
- Connect your JobNimbus account

<img width="461" height="128" src="https://github.com/user-attachments/assets/d7d17cb0-f231-4df6-a1f2-aedfc4e9c3fa" />

---

### Step 3: Add a Find Records Step

Add a **Zapier Tables** step to look up the corresponding Directorii lead:

- **Action Event:** Find Records
- Search by JobNimbus Contact ID to find the matching record in your lookup table

<img width="472" height="130" src="https://github.com/user-attachments/assets/616acfe8-944a-434c-977a-28619e08e90f" />
<img width="240" height="473" src="https://github.com/user-attachments/assets/5b10313c-a611-4f77-a948-f49095cdd90a" />

---

### Step 4: Add a Filter Step

Add a **Filter by Zapier** step to only continue if the lead exists in Directorii. This ensures the Zap only processes leads that were originally created through Directorii.

<img width="462" height="128" src="https://github.com/user-attachments/assets/2fc8c177-72a7-48b8-b38e-d8fc848b0911" />
<img width="242" height="393" src="https://github.com/user-attachments/assets/cc02b47f-721f-47c7-b5cc-446ac760ed0e" />

---

### Step 5: Add a Code Step to Format Data

Add a **Code by Zapier** step with the following JavaScript:

```js
const jsonModel = {
  recordType: inputData.RecordType,
  status: inputData.Status,
};

return { result: JSON.stringify(jsonModel)};;
```

<img width="464" height="127" alt="Снимок экрана 2026-01-28 в 21 14 20" src="https://github.com/user-attachments/assets/2f0d356d-b006-4f53-a928-0b7d439e913b" />
<img width="621" height="240" alt="Снимок экрана 2026-01-28 в 21 14 50" src="https://github.com/user-attachments/assets/112aa389-342f-4bff-bed6-561f0fc1c835" />

---

### Step 6: Update the Table Record

Add a **Zapier Tables** step to update the lookup table with the latest status information:

- **Action Event:** Update Record
- Update the relevant fields with the new status data

<img width="468" height="134" src="https://github.com/user-attachments/assets/899dc8b7-e121-4875-aa1d-00d6cbbb1749" />
<img width="180" height="934" src="https://github.com/user-attachments/assets/02d0857c-5a79-455a-9d07-7caebc0edac3" />

---

### Step 7: Add a Code Step to Detect Changes

Add another **Code by Zapier** step to compare old and new values:

```js
let result='';
if(inputData.OldRecordType !== inputData.RecordType){
    result=`"Record Type Name" changed: ${inputData.OldRecordType ?? ''} -> ${inputData.RecordType}`
}

if(inputData.OldStatus !== inputData.Status){
    result+=`${result && '\n'}"Status Name" changed: ${inputData.OldStatus ?? ''} -> ${inputData.Status}`
}

return { result: result};
```

<img width="300" height="93" src="https://github.com/user-attachments/assets/96077300-c632-484d-9d0e-266a57f610de" />
<img width="1065" height="333" src="https://github.com/user-attachments/assets/dc39a5c5-9691-4b36-b9dc-3257afbed231" />

---

### Step 8: Add a Filter Step

<img width="344" height="96" src="https://github.com/user-attachments/assets/320f51eb-b6d4-4fd2-95d5-20b5efba69ec" />
<img width="274" height="467" src="https://github.com/user-attachments/assets/d221f9fb-89e7-45d8-a24a-70aea144653d" />

---

### Step 9: Send the Update to Directorii

Add a **Webhooks by Zapier** step to notify Directorii of the status change:

- **Action Event:** POST
- **URL:** `https://contractors.directorii.com/api/v1/public-api/lead/task-and-notes/create`
- **Payload Type:** JSON
- **Data:** Include the lead ID and the change message from the previous step
- **Authorization:** Contact your manager to obtain the required authorization credentials

<img width="530" height="138" src="https://github.com/user-attachments/assets/90f419d5-9864-4dc5-8c40-2471d2a787dd" />
<img width="271" height="675" src="https://github.com/user-attachments/assets/d7a3a6fb-1d1f-434b-8493-3ee8ce4045b2" />

---

### Step 10: Publish and Test

1. Turn on your Zap
2. Update a lead's status in JobNimbus
3. Check Directorii - you should see a comment from the bot indicating the status change

<img width="1800" height="1040" src="https://github.com/user-attachments/assets/b96914c6-c1ac-4c90-a30e-75cef9ed253e" />











