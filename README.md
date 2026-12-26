# 🎄 𝕾𝖑𝖊𝖎𝖌𝖍-𝖙𝖍𝖊-𝖈𝖔𝖉𝖊 3.0 — A Shared Christmas Tree

Welcome to **𝕾𝖑𝖊𝖎𝖌𝖍-𝖙𝖍𝖊-𝖈𝖔𝖉𝖊 3.0**! 🎅✨  
You are invited to contribute a unique, coded ornament to our shared virtual Christmas tree. Your creation will be dynamically loaded into a detailed **3D living room scene**, where visitors can orbit the room and inspect your work in an isolated 3D viewer.

---

## 📝 Participant Registration

> [!IMPORTANT]
> To be officially registered for this event and receive your certificate, you **must** add your details to the participant list below.

### How to Register
1. Copy this template:
   ```text
   | Name | College | Sem & Branch | Email | Phone | GitHub Username |
   ```
2. Edit this `README.md` file.
3. Paste your filled-in details as a new row at the bottom of the table below.

### Registered Participants

| Name | College | Sem & Branch | Email | Phone | GitHub Username |
| :--- | :--- | :--- | :--- | :--- | :--- |
| John Doe | ABC Institute | Sem 4, CSE | john@gmail.com | +91 9876543210 | `johndoe123` |
| *(Add your details here!)* | | | | | |

---

## 🛠️ How to Participate

To get your decoration on the tree, submit your files via a **GitHub Pull Request**. Follow these steps carefully:

### Step 1: Fork and Clone
1. Navigate to the `sleigh-the-code-submissions` repository.
2. Click the **Fork** button in the top-right corner to create a copy of the repo in your own GitHub account.
3. Clone your forked repository to your local machine:
   ```bash
   git clone [https://github.com/](https://github.com/)[YOUR_USERNAME]/sleigh-the-code-submissions.git
   cd sleigh-the-code-submissions
   ```

---

### Step 2: Create Your Submission Folder
Create a folder named **exactly** after your GitHub username inside the `submissions/` directory.

**Required Directory Structure:**
```text
sleigh-the-code-submissions/
└── submissions/
    └── [your-github-username]/
        ├── metadata.json
        └── [your-asset-file].glb   # (or .png)
```

---

### Step 3: Create Your Asset
You can submit either a **3D model** or a **2D image**.

#### 🧊 Option A: 3D Decoration *(Recommended)*
* **Format:** `.glb` (Binary glTF) only.
* **Origin:** The model must be centered at the origin `(0, 0, 0)`. If it is offset, it will not rotate or zoom correctly in the viewer.
* **Geometry:** A complete 360-degree model. No background planes, floors, or lighting rigs.
* **Textures:** All materials and textures must be embedded within the `.glb` file.
* **Optimization:** Keep polygon counts low to ensure the scene remains smooth for all users.
* **Scale:** Design it to be a small ornament (e.g., a bauble, a tiny toy, a star).

#### 🖼️ Option B: 2D Decoration
* **Format:** `.png` only.
* **Transparency:** Must have a fully transparent background.
* **Alignment:** Ensure the artwork is centered within the image canvas.
* **Style:** The asset will be rendered as a non-tone-mapped plane to preserve your original colors.

---

### Step 4: Create the `metadata.json` File
The system uses a strict
