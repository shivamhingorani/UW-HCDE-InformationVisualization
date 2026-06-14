# HCDE 411: Information Visualization

**Institution:** University of Washington  
**Term:** Fall 2021

---

## About the Course

HCDE 411 is a comprehensive introduction to information visualization — the principles, practice, and tools for turning data into visual representations that communicate insight. The course covers the full pipeline: cleaning and preparing data, choosing encodings that match the data's structure, building static and interactive visualizations, applying color effectively, and framing a visual narrative for an audience.

The course runs three parallel tracks. Assignments build toward polished deliverables: evaluating existing visualizations critically, then producing original analysis culminating in a Tableau dashboard. Labs develop hands-on tool fluency in spreadsheets, Tableau, and Python. In-class activities apply concepts immediately after they're introduced — remaking a misleading chart, building a color palette, running a Grammar of Graphics exercise — keeping theory grounded in practice.

---

## Topics Covered

### Visual Perception and Critique
The course opens by developing a critical vocabulary for evaluating visualizations. The first assignments identify what separates effective visualizations from weak ones, then apply that vocabulary in structured critiques of both static and interactive examples from the wild. In-class activities reinforce this: remaking a poorly designed graph, constructing a deliberately misleading chart to understand how visualizations can deceive.

### Data Encoding and Representation
A foundational unit covers the theory of data encoding: how visual variables (position, length, area, color, shape) differ in their expressive power and how the choice of encoding should be driven by the type of data and the question being asked. Data manifestation exercises apply these principles; a Grammar of Graphics activity introduces the compositional model underlying tools like ggplot and Vega-Lite.

### Data Cleaning and Preparation
Before data can be visualized it must be cleaned. Labs cover data cleaning and manipulation in both spreadsheets (Excel) and Python (pandas), working with real datasets including bike and pedestrian counts, car sales data, and retail orders. A Tableau-based cleaning lab covers the same workflow in a visual environment.

### Static Visualization
The exploratory visual analysis assignment is the first major original project: selecting a dataset, cleaning it, exploring it visually in Tableau, and producing a written analysis. Labs in Python (matplotlib, seaborn) cover programmatic chart construction, developing fluency for visualizations that need more control than a point-and-click tool provides.

### Interaction, Animation, and the Web
A dedicated unit addresses what changes when visualizations become interactive: how interaction changes the viewer's relationship to the data, when animation helps and when it distracts, and how to implement interactivity in the browser using Plotly. A lab builds an interactive web visualization using UFO sighting and bird strike datasets.

### Color
Two color palette sessions cover the perceptual and communicative dimensions of color in visualization: sequential vs. diverging vs. categorical palettes, accessibility considerations for colorblind viewers, and how color can encode data or simply create hierarchy and emphasis.

### Storytelling with Data
A late-quarter unit addresses data storytelling — how to sequence and frame visualizations to carry a reader through an argument. The culminating assignment packages the exploratory analysis into a polished Tableau dashboard designed to communicate findings to an audience, accompanied by a presentation.

---

## Repository Structure

```
(411) Information Visualization/
├── Assignments/
│   ├── (1) Strong and Weak Visualizations.pages
│   ├── (2) Static Visualization Critique.pages
│   ├── (3) Interactive Visualization Critique.pages
│   ├── (4) Exploratory Visual Analysis/
│   │   ├── Data.numbers
│   │   ├── Workbook.twb
│   │   └── Paper.pdf
│   └── (5) Visual Analysis Dashboard & Presentation.twbx
├── Labs/
│   ├── (1A) Basic Data Cleaning & Manipulation in Spreadsheets.xlsx
│   ├── (1B) Data Cleaning in Tableau.twbx
│   ├── (2A) Data Manipulation in Python/
│   ├── (2B) Python Visualizations/
│   └── (3) Interactive Web Visualization/
└── In-class Activities/
    ├── (2.1) Data Manifestations.pdf
    ├── (2.2) Data Encoding Exercise.pdf
    ├── (3.1) Remake a Graph.pdf
    ├── (3.2) Visualization Critique.pdf
    ├── (4.2) Visual Analysis.pdf
    ├── (5.1) Interaction & Animation.pdf
    ├── (5.2) Make a Misleading Chart.pdf
    ├── (6.1) Intro to Jupyter Notebooks/
    ├── (6.2) Color Palettes – Part 1.pdf
    ├── (7.1) Color Palettes – Part 2/
    ├── (8.1) GoG Activity.pdf
    ├── (8.2) Data Visualization Competition with Morph Charts or SandDance.pdf
    ├── (9.1) Storytelling Activity.pdf
    └── (11.1) Peer Evaluations.docx
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Tableau | Interactive visualization, dashboards, data exploration |
| Python (pandas) | Data cleaning and tabular manipulation |
| Python (matplotlib / seaborn) | Programmatic static chart construction |
| Plotly | Interactive web-based visualizations |
| Jupyter Notebooks | Interactive Python environment for analysis and visualization |
| Excel / Numbers | Spreadsheet-based data cleaning and manipulation |
| Morph Charts / SandDance | In-class visualization competition and exploration tools |
