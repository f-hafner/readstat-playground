---
author: Flavio Hafner
title: Dr. Duck Update
marp: true
theme: gaia
paginate: false 
size: 16:9

footer: ![h:50](./images/netherlands-escience-center-logo-RGB.svg) Dr. Duck -- Flavio/Suvayu
style: |
  /* NL eScience Center Brand Colors */
  @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700&display=swap');
  @import url('https://fonts.googleapis.com/css2?family=Assistant:wght@400;600;700&display=swap');

  :root {
    --primary-blue: #00A3E0;
    --dark-blue: #003049;
    --light-blue: #E6F4FA;
    --accent-orange: #F39200;
  }

  section {
    font-family: 'Assistant', sans-serif;
    color: var(--dark-blue);
    background-color: #fff;
    padding: 40px;
    font-size: 2em;
  }

  h1, h2 {
    color: var(--primary-blue);
    font-family: 'Nunito', sans-serif;
  }

  /* Title Slide Style */
  section.title {
    background-color: var(--dark-blue);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    text-align: center;
    font-family: 'Nunito', sans-serif;
  }

  section.title h1 {
    color: #fff;
    font-size: 2.5em;
    border-bottom: 3px solid var(--primary-blue);
  }

  section.title footer, section.title header {
    display: ;
  }

  /* Inverted Slide for emphasis */
  section.invert {
    background-color: var(--primary-blue);
    color: white;
  }

  section.invert h2 {
    color: white;
  }

  blockquote {
    border-left: 10px solid var(--primary-blue);
    background: var(--light-blue);
    font-style: italic;
    font-family: 'Nunito', sans-serif;
  }

  footer {
    font-size: 0.5em;
    color: #888;
    text-align: left;
  }

---

<!-- _class: lead -->

# &#129414; Scientific Duck: Extensions for scientific file formats &#129414;

### NLeSC

*Flavio / Suvayu*

Dec 3rd, 2026


---

# **Can we leverage DuckDB extensions for processing scientific data?**

&#9745; Protein files `mmCIF` & `PDB` become SQL-queryable
- Next steps?


&#9745; For statistical file formats: $\geq$ 2x-4x speedup over established tools
- Make `ReadStat` DuckDB-ready
- Make `duckdb-read-stat` fast and feature-complete
- Explore community adoption: NL-LENS/CBS, DANS/Dataverse
- Competing Rust/polars implementation is less portable/focuses less on correctness



