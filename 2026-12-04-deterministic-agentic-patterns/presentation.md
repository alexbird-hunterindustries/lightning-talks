---
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('./images/background.jpg')
footer: 
color: #000
breaks: 'off'
---
<style>
:root {
  font-family: 'Baskerville', serif;
}
.space-above {
    margin-top: 24px;
}

.row {
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    align-items: center;
}

.row > * {
    margin-top: auto;
    margin-bottom: auto;
}

.title-page {
    font-size: 2em;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    height: 50%;
    margin-bottom: 300px;
}
.picture-frame {
    border: 2px solid black;
    border-radius: 4px;
}

.columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
}

h1 + h2 {
    font-weight: normal;
    font-style: italic;
    font-size: 22pt;
}

.title-page h1 + h2 {
    font-size: 0.8em;
}

</style>

<div class="title-page">
<h1>Deterministic Agentic Patterns</h1>
</div>

---

## Insight

The bot writes a lot of throwaway plans and scripts

---

## Summary

- bot makes reviewable artifact
  - in version control
- review the artifact
- run/execute the artifact

---

## Principles

- Review code/markdown, not chat output
  - "I want to do X; write the plan in X.md"
  - "I want to investigate X; write a script to find the answers"
- Prompt as a pointer to markdown
  - "Read X, follow the plan"

---

## "Do the thing"

- bot → markdown plan
  - skill, adr, or other
- new chat: implement markdown plan

---

## "Write the doc"

- bot → analysis script
- analysis script → summary
- summary into doc

---

## "Review the thing"

- bot → review script
- run the script

