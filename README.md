# CR3BP binary-star project: deliverables

| Item | File |
|---|---|
| Final report (Word, editable) | `CR3BP_Final_Report.docx` |
| Final report (PDF, equations verified) | `CR3BP_Final_Report.pdf` |
| Notebook (code + results + figures) | `CR3BP_study.ipynb` (outputs already embedded) |
| Same code as a script | `cr3bp_study.py` |
| Data (CSV/JSON) | `data/` (dictionary in report, Appendix B) |
| Figures (PNG, 200 dpi) | `figures/` |
| Optional interactive explorer | `interactive_simulator/cr3bp_simulator.html` (open in a browser) |
| Report-building scripts | `tools/` (needs pandoc; not required to use the results) |

## Reproduce every number and figure
    pip install numpy scipy matplotlib pandas sympy
    python cr3bp_study.py          # ~1 minute; writes data/ and figures/ next to the script
    # optional: CR3BP_OUT=/some/folder python cr3bp_study.py

The run ends by printing the verification table (38 checks, all pass).
Before submitting: add group names on the title page, write Section 13.3 (reflection) in your own words,
and check the equations display correctly in your Word version (the PDF is the reference copy).
