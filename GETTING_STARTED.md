# Getting Started with salesforce_mcp — Step by Step

This guide walks you through your Salesforce DX project **one step at a time**. Do each step in order.

---

## Step 1: Install the Salesforce CLI

You need the **Salesforce CLI** (`sf`) on your machine.

**On macOS (recommended):**
```bash
brew install sf
```

**Or with npm:**
```bash
npm install -g @salesforce/cli
```

**Check it worked:**
```bash
sf --version
```
You should see a version number (e.g. `@salesforce/cli/2.x.x`).

---

## Step 2: Install project dependencies

From the **project root** (`salesforce_mcp/`):

```bash
cd /Users/vinoth/Desktop/Salesforce/salesforce_mcp
npm install
```

This installs ESLint, Prettier, Jest for LWC, and other dev tools defined in `package.json`.

---

## Step 3: Log in to a Salesforce org

You need to connect the CLI to a Salesforce org (Developer, Sandbox, or Production).

**Browser-based login (easiest):**
```bash
sf org login web
```
A browser window opens; sign in with your Salesforce credentials. The CLI will remember this org.

**Set it as the default org for this project:**
```bash
sf config set target-org <alias-or-username>
```
Use the alias or username shown after login (e.g. `mydevorg`).

**Check which org is default:**
```bash
sf org list
```

---

## Step 4: (Optional) Create a scratch org

If you want a **temporary org** for development (no impact on shared sandboxes):

```bash
sf org create scratch --definition-file config/project-scratch-def.json --alias my-scratch --set-default
```

- `config/project-scratch-def.json` is already in your project (Developer edition, “vinoth company”).
- After creation, this scratch org becomes the default. Deploy and develop against it.

---

## Step 5: Deploy source to your org

Your project’s source lives under **`force-app/main/default/`**.

**Deploy everything in the project:**
```bash
sf project deploy start --source-dir force-app
```

**Deploy and run tests (e.g. for production):**
```bash
sf project deploy start --source-dir force-app --test-level RunLocalTests
```

Right now the project has no Apex or LWC yet, so deploy will succeed with no components. Once you add classes, LWC, etc., they will be deployed.

---

## Step 6: Know where to put your code

| Type of code        | Folder |
|---------------------|--------|
| Lightning Web Components | `force-app/main/default/lwc/` |
| Apex classes        | `force-app/main/default/classes/` |
| Apex triggers       | `force-app/main/default/triggers/` |
| Aura components     | `force-app/main/default/aura/` (create if needed) |

- **Create** new components (e.g. LWC or Apex) in these folders.
- **Deploy** with `sf project deploy start --source-dir force-app` (or deploy specific paths).

---

## Step 7: Pull changes from the org (optional)

If you or someone else changed metadata **in the org** and you want those changes in your project:

```bash
sf project retrieve start --source-dir force-app
```

Use this when you create or edit things in the org UI and want to keep your repo in sync.

---

## Step 8: Run local checks before commit

Your project has **Prettier** and **ESLint** (and Husky pre-commit hooks).

**Format and lint:**
```bash
npm run prettier
npm run lint
```

**Run LWC unit tests (when you add LWC):**
```bash
npm run test:unit
```

Fix any errors before pushing code.

---

## Quick reference

| Goal                    | Command |
|------------------------|---------|
| Log in                 | `sf org login web` |
| List orgs              | `sf org list` |
| Set default org        | `sf config set target-org <alias>` |
| Create scratch org     | `sf org create scratch --definition-file config/project-scratch-def.json --alias my-scratch --set-default` |
| Deploy project         | `sf project deploy start --source-dir force-app` |
| Retrieve from org      | `sf project retrieve start --source-dir force-app` |
| Run Apex (scripts)     | `sf apex run --file scripts/apex/hello.apex` |
| Run SOQL (scripts)     | `sf data query --query-file scripts/soql/account.soql` |

---

## You’re ready

1. **CLI installed** → Step 1  
2. **Dependencies installed** → Step 2  
3. **Logged in and default org set** → Step 3  
4. **(Optional) Scratch org** → Step 4  
5. **Deploy** → Step 5  
6. **Add code** in `force-app/main/default/` → Step 6  

If any step fails, check the error message and the [Salesforce CLI docs](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/). For the next step, we can walk through **creating your first LWC** or **your first Apex class** in this project.
