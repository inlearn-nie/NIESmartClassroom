# NIE Smart Classroom – Virtual Walkthrough

A narrated, browser-based virtual tour of the **NIE Smart Classroom**, a hybrid learning space. Visitors look around a real 360° photo of the room, open close-ups of each piece of classroom technology, view a 3D "dollhouse" model, and play short narrated scenarios showing how the room supports different ways of teaching.

It is a fully static website: no server code, database or build step.

---

## At a glance

| | |
|---|---|
| **Audience** | Faculty and staff planning lessons in the NIE Smart Classroom, and anyone who wants to see the room before using it |
| **Format** | Single-page web app (HTML + JavaScript + three.js) |
| **Length** | Guided tour of 13 chapters, about 4 minutes, narrated with captions |
| **Works on** | Recent Chrome, Edge, Safari or Firefox, on desktop, tablet or phone |
| **Needs** | To be served over http(s), and an internet connection (for three.js and fonts) |

---

## What visitors can do

### 1. Guided tour
A 13-chapter narrated tour (about 4 minutes) that moves through the room's 360° photo, with captions, a progress bar and chapter navigation. A "Tour complete" screen offers to replay the tour or explore freely.

### 2. Explore on my own
Drag to look around the 360° photo, pinch or scroll to zoom, and tap numbered markers to read about each feature. A **Dollhouse** view shows the room as a 3D model from above, and a **quad view** shows what remote learners see.

### 3. Explore by affordance (PST model)
Content is grouped into three types of affordance, following the PST model (Wang, 2024):

**Pedagogical – 8 ways of teaching, each a narrated scenario**
- Collaborative learning
- Comparison & critique
- Differentiated learning
- Flipped & blended learning
- Inquiry & project-based learning
- Microteaching & peer teaching
- Modelling technology-enabled pedagogy
- Reflective practice

Each scenario has a "Try it in your module" prompt, and lettered markers in the room show where the space supports that pedagogy.

**Technological – 9 features, with close-up photos**
- AI-enhanced tracking cameras
- Ceiling microphone
- Ceiling speaker
- Control panel
- Desktop PC & table
- Flexible seating (mobile tables and chairs on castors)
- High-definition webcams
- Interactive display panels
- Smart blinds and ceiling fans

**Social – 4 narrated scenarios on presence and interaction**
- Social presence
- Face-to-face dialogue
- Natural turn-taking
- Equitable participation

---

## Folder structure

```
nie-smart-classroom/
├── index.html              Entry page: all layout, styles, tour script and three.js scene
├── HOSTING.txt             Original hosting notes
├── README.md               This file
├── audio/                  Narration clips (MP3), one per chapter / feature / scenario
│   ├── intro.mp3, summary.mp3, layout.mp3 …     Tour chapters
│   ├── camera.mp3, mic.mp3, blinds.mp3 …        Technological features
│   ├── peda_*.mp3                               Pedagogical scenarios
│   └── soc_*.mp3                                Social scenarios
├── photos/                 Close-up photos of each feature (JPG)
├── pano/                   360° room photo as six cube faces (f, b, l, r, u, d) plus a front view
├── models/
│   └── nie_smart_classroom_furniture.json Furniture models (GLB, base64-encoded in JSON)
└── people/                 3D people used in the scenarios
    ├── glb_people.js       Binds each person model to the page's posing skeleton
    ├── teacher.js          Tutor figure (rigged from a photo-scan)
    ├── meilin.js           Alternate tutor figure
    ├── hair.js             Generates hairstyles for the people models
    └── models/*.glb        Person models (rig_male, rpm_girl, meilin)
```

All paths are relative, so the site works at a domain root or inside a sub-folder.

---

## Running it locally

The page **will not work if you double-click `index.html`** (file://), because browsers block the 3D models and scripts from loading off the disk. Serve it instead:

```bash
cd nie-smart-classroom
python -m http.server 8000
```

Then open <http://localhost:8000>.

---

## Hosting

Upload the contents of this folder to any static host: GitHub Pages, Netlify, an NTU/NIE web server, S3, nginx, Apache, etc. `index.html` is the entry page.

### GitHub Pages
1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. After a minute or two the site appears at `https://<account>.github.io/<repo-name>/`.

> **Note:** GitHub Pages on a **private** repository requires a paid GitHub plan (Pro, Team or Enterprise). On a free plan, either make the repository public or host on another service such as Netlify. With GitHub Enterprise, Pages for a private repo can also be restricted to signed-in organisation members.

---

## Updating content

| To change… | Edit / replace |
|---|---|
| Narration | The matching MP3 in `audio/` (keep the same file name). If the wording or length changes, also update that clip's caption times in `index.html` (`CUES`, `PEDA_CUES`, `SOC_CUES`) |
| Feature photos | The matching JPG in `photos/` |
| 360° view | The six cube faces in `pano/` (same names and square dimensions) |
| Text, captions, chapter order, markers | `index.html` (tour and feature data are defined in the page script) |

After replacing a file, hard-refresh the browser (Ctrl/Cmd + Shift + R) to bypass the cache.

---

## Technical notes

- **3D engine:** [three.js](https://threejs.org/) 0.160.0, loaded from `cdn.jsdelivr.net`
- **Fonts:** Atkinson Hyperlegible, Bricolage Grotesque and JetBrains Mono, from Google Fonts
- **Fallback:** if a device cannot start WebGL, the page shows a message suggesting a recent browser
- **Size:** about 31 MB in total; the largest single file is `people/models/meilin.glb` (~16 MB)

---

## Credits and references

- **Narration:** voiced by Mei Lin, an AI-generated presenter voice (Qwen3-TTS voice clone), one sentence at a time, with each sentence checked against the script by Whisper
- **Affordance framework:** Wang, Q. (2024). *Designing technology-mediated learning environments: Perspectives, processes, and applications.* Springer. <https://doi.org/10.1007/978-981-96-0680-1>
- **3D people** (remodelled: posed, rigged, restyled and recoloured), all under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):
  - "Rigged T-Pose Human Male w 50 Face Blendshapes" by Mike Alger (Sketchfab)
  - "Cute Korean Girl Full Body 3D Model" by HackNetAyush (Sketchfab)
  - "Young Teacher On The Move" by restore50 (photo-scan used for the tutor figure)
