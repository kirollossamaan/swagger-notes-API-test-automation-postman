# Swagger Notes API Test Automation

Automated API tests for the **Expand Testing Notes API** using a Postman collection. The collection covers health check, auth (register, login, change password), and full CRUD operations on notes.

**Default base URL:** `https://practice.expandtesting.com/notes/api`

---

## What’s in the project

| Item | Description |
|------|-------------|
| `Expand Testing Notes API.postman_collection.json` | Postman collection with all requests and test scripts |
| `newman/` | Folder where Newman HTML reports are saved (when using the extra reporter) |

### Request order (must run in sequence)

1. **Health Check** – Verify API is up and responds with 200  
2. **Register** – Create test user  
3. **Login** – Get auth token  
4. **Change Password** – Update password (optional flow)  
5. **Create Note** – Create a note (uses token from Login)  
6. **Update Note** – Update the created note  
7. **Delete Note** – Delete the note  

Tests use collection variables (e.g. `baseUrl`, `responseTimeLimitHealth`). You can override them in Postman or via Newman.

---

## Prerequisites

- **Node.js** (v14 or higher) – [nodejs.org](https://nodejs.org)
- **Newman** (Postman CLI) – install as below

Install Newman globally:

```bash
npm install -g newman
```

Optional: install the HTML Extra reporter for nicer reports:

```bash
npm install -g newman-reporter-htmlextra
```

---

## Two ways to run the tests

### Way 1: Run from Postman (GUI)

Use this when you want to run and debug requests manually or from the Postman app.

**Step 1 – Open Postman**  
- Launch the Postman desktop app (or use Postman for Web).

**Step 2 – Import the collection**  
- Go to **File → Import** (or press `Ctrl+O` / `Cmd+O`).  
- Click **Upload Files** or drag and drop the file.  
- Select `Expand Testing Notes API.postman_collection.json` from your project folder.  
- Click **Import**. The collection appears in the left sidebar under **Collections**.

**Step 3 – Open the collection**  
- In the left sidebar, click **Expand Testing Notes API** to expand it.  
- You will see all requests (Health Check, Register, Login, etc.) listed in order.

**Step 4 – (Optional) Set or change variables**  
- Click the collection name **Expand Testing Notes API**.  
- Open the **Variables** tab.  
- Edit **baseUrl** or other variables (e.g. `responseTimeLimitHealth`) if you need a different API URL or limits.  
- Click **Save** if prompted.

**Step 5 – Open the Collection Runner**  
- With the collection selected, click **Run** (or right‑click the collection → **Run collection**).  
- The **Collection Runner** window opens with all requests listed.

**Step 6 – Run the collection**  
- In the Runner, leave the default **Run order** (top to bottom) so requests run in the correct sequence.  
- Click the blue **Run Expand Testing Notes API** button.  
- Wait for the run to finish.

**Step 7 – View results**  
- In the Runner, you will see each request with a green (pass) or red (fail) indicator.  
- Click a request to see **Test Results**, **Response** body, and **Headers**.  
- Use this to debug any failing tests or inspect responses.

**When to use:** Manual testing, debugging, or exploring the API in the UI.

---

### Way 2: Run from the command line with Newman (CLI)

Use this for automation, CI/CD, or running the same tests from a terminal without opening Postman.

**Step 1 – Open a terminal**  
- Open **Command Prompt**, **PowerShell**, or **Terminal** (macOS/Linux).  
- Go to the project folder (where `Expand Testing Notes API.postman_collection.json` is located), for example:

  ```bash
  cd D:\Swagger_Notes_API_Test_Automation
  ```

**Step 2 – Choose how to run Newman**

You can run the collection in one of two ways:

- **Option A – `newman` command** (if Newman is installed globally).  
- **Option B – `npx newman`** (no global install; recommended on Windows if you see PowerShell script errors).

**Step 3a – Option A: Run with the `newman` command**  
- Make sure Newman and the HTML reporter are installed globally:  
  `npm install -g newman` and `npm install -g newman-reporter-htmlextra`.  
- From the project folder, run:

  ```bash
  newman run '.\Expand Testing Notes API.postman_collection.json' -r htmlextra --reporter-htmlextra-export "newman/report.html"
  ```

- This runs the collection and generates an HTML report saved to `newman/report.html`. Open that file in a browser to view the report.  
- **If you see a PowerShell error** (“running scripts is disabled”):  
  - Either run this once in PowerShell (as a one‑time fix):  
    `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`  
  - Or use **Option B** (Step 3b) instead, which avoids the script.

**Step 3b – Option B: Run with `npx`**  
- From the project folder, run:

  ```bash
  npx newman run '.\Expand Testing Notes API.postman_collection.json' -r htmlextra --reporter-htmlextra-export "newman/report.html"
  ```

- `npx` downloads or uses Newman without a global install and avoids the PowerShell script execution policy issue on Windows. The HTML report is saved to `newman/report.html`.

**Step 4 – Read the results**  
- Newman prints a summary in the terminal: number of requests, assertions, passed/failed, and total time.  
- Each request shows its status (e.g. 200 OK) and test results (pass/fail).  
- A non‑zero exit code usually means one or more tests failed (useful for CI).

**Step 5 – View the HTML report**  
- After the run, open `newman/report.html` in your browser to view the detailed HTML report.

**When to use:** Scripts, scheduled runs, and CI/CD (e.g. GitHub Actions, Jenkins, Azure Pipelines).

---

## Summary

| Goal | How to run |
|------|------------|
| Run in Postman (GUI) | Import collection → Run collection in Runner (Way 1) |
| Run in terminal / CI (with HTML report) | `newman run '.\Expand Testing Notes API.postman_collection.json' -r htmlextra --reporter-htmlextra-export "newman/report.html"` or same with `npx newman run` (Way 2) |
| Avoid PowerShell script errors on Windows | Use `npx newman run '.\Expand Testing Notes API.postman_collection.json' -r htmlextra --reporter-htmlextra-export "newman/report.html"` (Way 2, Option B) |

---

## References

- [Newman CLI documentation](https://www.npmjs.com/package/newman)
- [Expand Testing Notes API](https://practice.expandtesting.com/notes/api) (default base URL)
