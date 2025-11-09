# Matrix Build Workflow (be6683f)

This repository contains a GitHub Actions workflow demonstrating a **matrix build strategy** with **artifact uploads**.

The workflow:
- Runs **3 parallel jobs** using different Python versions (`3.9`, `3.10`, `3.11`)
- Generates a unique build artifact for each matrix variant
- Uploads artifacts with the prefix `build-be6683f-<variant>`
- Includes the required identifier step: `matrix-be6683f`

---

## Files
- `.github/workflows/matrix-be6683f.yml` — Workflow configuration file

---

## Contact
For any queries, contact:

**23f2000701@ds.study.iitm.ac.in**
