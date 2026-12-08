# GI Research Annotation Tool

A lightweight, browser-based annotation study for gastrointestinal (GI) endoscopy images. The tool lets each annotator review assigned cases, mark an abnormality with a bounding box, classify it, and write a clinical question and reference answer.

## Features

- Three annotator profiles: `doc_A`, `doc_B`, and `doc_C`
- 150 endoscopy images
- Image-level abnormality bounding boxes
- Lesion type and severity classification
- Clinical question and reference answer entry
- Annotator confidence score
- Automatic browser storage between sessions
- JSON Lines export for each annotator
- Responsive layout for desktop and mobile browsers

## Quick Start

The project requires no build step or package installation.

1. Clone or download the repository.
2. Open `index.html` directly in a modern browser, or serve the repository with a local HTTP server:

   ```bash
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000`.
4. Select an annotator ID and start the study.

Use `index.html` for the current annotation interface. `annotator.html` is a duplicate copy of the interface.

## Annotation Workflow

1. Select `doc_A`, `doc_B`, or `doc_C`.
2. Review the endoscopy image.
3. Drag across the main abnormality to draw one bounding box.
4. If no abnormality is present, select **No abnormality in this image** instead.
5. Enter a clinically phrased question and a short reference answer.
6. Select the lesion type and severity.
7. Set a confidence score from `0` to `100`.
8. Select **Save and next** to continue.

The **Back** button moves to the previous case. Progress and completed answers are saved separately for each annotator in the browser's local storage.

## Exporting Annotations

Select **Download my annotations** to download a `.jsonl` file:

```text
annotations_<annotator_id>.jsonl
```

Each line contains one saved case in JSON format.

| Field | Description |
| --- | --- |
| `case_id` | Unique image/case identifier |
| `file` | Source image path |
| `doctor_id` | Selected annotator ID |
| `question` | Clinically phrased question |
| `answer` | Short reference answer |
| `lesion_type` | Selected lesion classification or `normal` |
| `severity` | Selected severity or `none` |
| `confidence` | Annotator confidence from `0` to `100` |
| `no_lesion` | Whether the image was marked as normal |
| `box` | Normalized bounding box coordinates |
| `w` | Original image width |
| `h` | Original image height |
| `bbox` | Bounding box converted to pixel coordinates `[x1, y1, x2, y2]` |

Example export record:

```json
{"case_id":"C0140","file":"images/C0140.jpg","doctor_id":"doc_A","question":"Is there a polyp visible?","answer":"Yes, a polyp is visible.","lesion_type":"polyp","severity":"mild","confidence":80,"no_lesion":false,"box":[0.25,0.30,0.55,0.60],"w":1024,"h":768,"bbox":[256,230,563,461]}
```

`box` stores coordinates as fractions of the displayed image width and height. `bbox` contains integer coordinates based on the original image dimensions.

## Project Structure

```text
GI_Research_project/
├── index.html                   # Annotation interface
├── annotator.html               # Duplicate annotation interface
└── annotation_study/
    ├── cases.js                 # Annotator assignments
    └── images/
        └── C0000.jpg–C0149.jpg  # 150 endoscopy images
```

## Study Notes

- Work should be completed by each annotator using their assigned browser profile.
- Clearing browser data may remove unsaved or saved in-browser progress.
- Download exports regularly and store them securely.
- The annotation data is stored locally and is not automatically uploaded to a server.
