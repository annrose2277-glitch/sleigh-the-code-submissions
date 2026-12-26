# 🎄 𝕾𝖑𝖊𝖎𝖌𝖍-𝖙𝖍𝖊-𝖈𝖔𝖉𝖊 3.0 — A Shared Christmas Tree

Welcome to **𝕾𝖑𝖊𝖎𝖌𝖍-𝖙𝖍𝖊-𝖈𝖔𝖉𝖊 3.0**! You are invited to contribute a unique, coded ornament to our shared virtual Christmas tree. Your creation will be dynamically loaded into a detailed 3D living room scene, where visitors can orbit the room and inspect your work in an isolated 3D viewer.

## 🛠️ How to Participate

To get your decoration on the tree, you must submit your files via a **GitHub Pull Request**. Follow these steps exactly:

### Step 1: Fork and Clone
1. Navigate to the `sleigh-the-code-submissions` repository.
2. Click the **Fork** button in the top-right corner to create a copy of the repo in your own account.
3. Clone your forked repository to your local machine:
   ```bash
   git clone https://github.com/[YOUR_USERNAME]/sleigh-the-code-submissions.git
   cd sleigh-the-code-submissions
   ```

### Step 2: Create Your Submission Folder
You must create a folder named exactly after your **GitHub username** inside the `submissions/` directory.

**Required Directory Structure:**
```text
sleigh-the-code-submissions/
└── submissions/
    └── [your-github-username]/
        ├── metadata.json
        └── [your-asset-file].glb  (or .png)
```

### Step 3: Create Your Asset
You can submit either a 3D model or a 2D image.

#### 🧊 Option A: 3D Decoration (Recommended)
*   **Format**: `.glb` (Binary glTF) only.
*   **Origin**: The model **must be centered** at the origin $(0,0,0)$. If it is offset, it will not rotate or zoom correctly in the viewer.
*   **Geometry**: A complete 360-degree model. No background planes, floors, or lighting rigs.
*   **Textures**: All materials and textures must be **embedded** within the `.glb` file.
*   **Optimization**: Keep polygon counts low to ensure the scene remains smooth for all users.
*   **Scale**: Design it to be a small ornament (e.g., a bauble, a tiny toy, a star).

#### 🖼️ Option B: 2D Decoration
*   **Format**: `.png` only.
*   **Transparency**: Must have a **fully transparent background**.
*   **Alignment**: Ensure the artwork is centered within the image canvas.
*   **Style**: The asset will be rendered as a non-tone-mapped plane to preserve your original colors.

### Step 4: Create the `metadata.json` File
The system uses a strict metadata check to place your ornament and register your participation. Create a file named `metadata.json` inside your folder with this exact structure:

```json
{
  "name": "Your Full Name",
  "college": "Your College/University Name",
  "sem_branch": "Semester X, Branch Name",
  "email": "yourname@gmail.com",
  "phone": "+91 XXXXXXXXXX",
  "type": "3D",
  "asset": "your-ornament.glb"
}
```

> [!IMPORTANT]
> **⚠️ MANDATORY INFORMATION:** Please fill out all fields in the `metadata.json` file accurately. This data is required for registration, credits, and certification. **Submissions with missing or "placeholder" information will be rejected.**

*   **`name`**: The name displayed in the UI when your ornament is clicked.
*   **`college`**: Full name of your institution.
*   **`sem_branch`**: Your current semester and academic branch (e.g., "Sem 4, CSE").
*   **`email`**: A valid Gmail address for communication.
*   **`phone`**: Your contact number including country code.
*   **`type`**: Must be exactly `"3D"` or `"2D"`.
*   **`asset`**: The exact filename of your uploaded asset (case-sensitive).

### Step 5: Submit via Pull Request
1. Add and commit your changes:
   ```bash
   git add .
   git commit -m "Add ornament submission for [Your Name]"
   git push origin main
   ```
2. Go to the original `sleigh-the-code-submissions` repository on GitHub.
3. Click **"Compare & pull request"** and submit it for review.

---

## ✅ Submission Checklist
Before submitting your Pull Request, verify the following:
- [ ] My folder is inside `submissions/` and matches my GitHub username.
- [ ] I have included a `metadata.json` file with **all personal details filled out**.
- [ ] The `type` field in my JSON (`"3D"` or `"2D"`) matches my file extension.
- [ ] (3D) My model is a `.glb` and is centered at $(0,0,0)$.
- [ ] (3D) I have removed all floor planes and background objects.
- [ ] (2D) My image is a `.png` with a transparent background.
- [ ] My asset filename in the folder matches the `asset` field in `metadata.json` exactly.
