## Arid Ahsan Dodul

Data annotator in Dhaka, Bangladesh. **Image, video, text and audio.** I document the decisions behind the labels.

### What I have delivered

| Modality | Work | Platform |
|---|---|---|
| **Image** | 10-image comparison across five platforms; Roboflow used a 5-image polygon/mask subset | CVAT, Roboflow, Supervisely, Label Studio, Labelbox |
| **Video** | 300 frames, 6 tracks, 762 hand-placed boxes | CVAT |
| **Text** | 22 documents, 405 entity spans, 938 records | Label Studio |
| **Audio** | 12 conversational clips, 323 regions, 1,185 records | Label Studio |

Before that: **1,200 to 1,300 images a day** in production on an aquaculture computer-vision project, reviewing a peer annotator's output daily.

### Three repositories

**[fish-annotation-portfolio](https://github.com/aridahsandodul/fish-annotation-portfolio)**: the work. Exports, schemas, screenshots, and a guidelines document taken through 17 dated revisions with recorded reasons.

**[annotation-export-qa](https://github.com/aridahsandodul/annotation-export-qa)**: the checks that read an export and report what is wrong with it. **Its main document records 5 wrong checks**, why each was wrong, and which ones were deleted.

**[coco-export-audit](https://github.com/aridahsandodul/coco-export-audit)**: the same kind of checks for COCO exports, plus a cross-check against a Datumaro export of the same task. On 2 exports from the portfolio, it reports every documented defect that lives in the JSON, and nothing else. Its tests catch all 86 deliberately broken copies of its code. Built with an AI coding agent (Claude); I directed and edited the code.

### How I work

**Edge cases get written down with the reasoning**, because the decision matters more than the label and a decision nobody recorded gets made differently next week.

**I state limits.** The comparisons in that portfolio measure repeatability for one annotator across tools. They do not establish inter-annotator agreement or independent accuracy, and they say so.

**I correct in public.** A licence was wrong and got corrected. A false completion claim sat in a shipped file for two days and now carries a dated correction rather than a silent edit. Two findings were retracted outright.

### Languages

Bengali (native) · English (fluent) · Spanish (intermediate)

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/arid-ahsan-dodul/) · [Substack](https://aridahsandodul.substack.com)

**Open to remote annotation and data QA work.**
