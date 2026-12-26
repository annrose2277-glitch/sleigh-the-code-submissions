🎄 Sleigh the Code: The Great Virtual Ornament Challenge 💻
Leave your mark on the digital forest! ❄️

Welcome to Sleigh the Code, a collaborative art and coding event. We are building a massive, interactive 3D Christmas tree, and we need your creativity to decorate it. Whether you are a master of 3D sculpting, a 2D digital artist, or a Python enthusiast, your work will be dynamically loaded into our virtual world for everyone to see.

🚀 Your Mission: How to Submit
To ensure your creation hangs perfectly on the tree, please follow this a precise "blueprint" for your submission.

📂 Step 1: The Folder Blueprint
Your submission needs its own home. Create a folder inside the submissions/ directory named exactly after your GitHub username.

The layout should look exactly like this:

text


sleigh-the-code-submissions/
└── submissions/
    └── your-github-username/
        ├── metadata.json
        └── your-ornament.glb  (or .png)
📄 Step 2: The Identity Card (metadata.json)
The virtual tree reads this file to know who created the art and how to render it. Create a file named metadata.json with the following format:

json


{
  "name": "Your Full Name",
  "type": "3D", 
  "asset": "your-ornament.glb"
}
name: The name that will glow in the UI when someone clicks your ornament.
type: Must be either "3D" or "2D".
asset: The exact filename of your upload (including the extension).
🎨 Choose Your Path: Asset Requirements
🧊 Path A: The 3D Sculptor (Preferred)
Create a tangible piece of digital art that visitors can rotate and admire.

Format: .glb (Binary glTF) only.
The Golden Rule: Center your model at the origin 
(
0
,
0
,
0
)
(0,0,0). This ensures it rotates on its own axis and doesn't "fly away" when zoomed.
The Details:
Geometry: A complete 360-degree model.
Materials: All textures must be embedded inside the .glb.
Cleanliness: No floors, no background planes, and no watermarks.
Performance: Keep your polygon count optimized so the tree stays smooth!
Scale: Imagine it as a small ornament—not a giant building!
🖼️ Path B: The 2D Designer
Add a pop of color and style with a digital illustration.

Format: .png only.
The Golden Rule: Must have a fully transparent background.
The Details:
Quality: High resolution, but reasonable file size.
Alignment: Ensure your artwork is centered on a square canvas.
🛠️ Pro Tips for Coders
If you are generating your ornaments using Python, we recommend these powerful libraries to get the job done:

For 3D: Use trimesh or bpy (Blender Python API) for precise .glb exports.
For 2D: Use Pillow (PIL) to handle alpha channels and transparency.
✅ The Final Checklist
Before you hit "Submit," run through this list to ensure your ornament appears:

 My folder is in submissions/ and named after my username.
 I have included a metadata.json file.
 The filename in my JSON matches my actual file exactly.
 (3D) My model is a .glb and centered at 
(
0
,
0
,
0
)
(0,0,0).
 (3D) I have removed all background floors/planes.
 (2D) My image is a .png with a transparent background.
We can't wait to see what you create. Happy Coding! 🎅✨*
