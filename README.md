# Television Energy Insights — Static Website

A small, accessible website that tells a simple data story about **TV energy use in Australia**. Built for **COS30045 – T03: Communicating Data Insights**. The site uses plain HTML/CSS with images exported from analysis tools (no JS routing).

- Pages: **Home**, **Televisions**, **About Us**
- Charts: exported PNGs for reliability and easy deployment
- Extras: a tiny cost estimator on Home for kWh/day and daily cost

---

## Data Story

### Audience & Needs
- **Who:** Australian consumers buying TVs.  
- **What they want:** affordable, **energy‑efficient**, **good‑sized** TVs.  
- **How they prefer info:** **simple, visual insights** rather than technical detail.

### Questions We Answer (and where on the site)
1. **What TV screen technologies are available?** → *Televisions · Chart 1 (Pie)*  
   *Finding:* Most models are LCD LED; OLED is less common.
2. **What screen sizes are most frequent?** → *Chart 2 (Bar)*  
   *Finding:* **55-inch** is the most common, followed by 42–50".
3. **Which brands dominate the market?** → *Chart 3 (Bar)*  
   *Finding:* Samsung, Kogan, and LG have many models available.
4. **Which screen types use the least power?** → *Chart 4 (Bar)*  
   *Finding:* **LCD** tends to consume less power; OLED slightly more.
5. **How does screen size affect power use?** → *Chart 5 (Scatter)*  
   *Finding:* Larger screens usually draw more power (positive relationship).
6. **Do bigger TVs mean worse star ratings?** → *Chart 6 (Scatter)*  
   *Finding:* Star ratings are fairly distributed; bigger TVs **can still be efficient**.

### Design Choices
- Plain language summaries next to each chart so non‑technical readers can act quickly.
- Consistent card layout and large figure captions to emphasise key takeaways.
- Images instead of live charts to keep the site light and easy to host anywhere.

---

## About the Data

### Data source
Public data derived from the **Australian Government Energy Rating Register** for televisions (brand, model, screen size, screen technology, star‑rating index, average mode power, etc.).

### Data processing
- Imported the register export into KNIME / spreadsheet tools.
- Filtered to televisions; removed obvious duplicates and rows with missing critical fields (e.g., size, power, or brand).
- Standardised categorical values (e.g., *LCD (LED)* vs *LCD*) and normalised sizes to inches.
- Created aggregates for counts by size and brand; computed medians for power by screen tech.
- Exported final visuals to **PNG** and placed them in the site as static images.

### Privacy
- Dataset contains **product‑level** information only (no personal data).  
- No individual‑level or sensitive data is published on this site.

### Accuracy & limitations
- Register entries can contain **inconsistencies** (naming, missing fields, duplicates).  
- Power consumption varies by picture mode and usage; our figures summarise available fields and are **not exact for every model**.  
- Images show a snapshot from the processed dataset; the market changes over time.

### Ethics
- The site aims to **inform purchase decisions** with clear, honest summaries.  
- We avoid brand promotion; charts present counts and medians only.  
- We note limitations and encourage readers to verify with current model specifications.

---

## Run Locally
This is a static site; any static server or direct file open works.

```bash
# Option 1: VS Code Live Server or similar
# Option 2: Python simple server
python -m http.server 8080

# Then visit:
# http://localhost:8080/index.html
```

---

## AI Declaration
I used **ChatGPT** and **GitHub Copilot** to help with:
- Drafting page structure, accessible wording, and readme sections.
- Generating boilerplate HTML/CSS and refactoring the site to static pages.
- Creating captions and summarising insights from my own analysis results.

What I **did myself**:
- Cleaned and aggregated the dataset; chose the questions; built/validated the charts; exported images; and verified all numbers and statements shown on the site.

I reviewed and edited all AI‑assisted text to ensure it aligns with the coursework requirements and accurately reflects my analysis.

---

## Acknowledgements
- Power icon provided in the brief (`PowerIcon.png`).  
- Built by **Ho Sheng Yang** for **COS30045** coursework.
