<p align="center">
  <img src="docs/readme/project-art.webp" alt="Optical reviewer comparing a resume with a job brief and report" width="220">
</p>

<h1 align="center">Advanced AI Résumé Enhancer</h1>

<p align="center"><strong>Turn a résumé and a target job description into a review the applicant can keep.</strong></p>

The version 9 Streamlit app extracts text from PDF uploads, evaluates sections and keyword coverage against a job description, and assembles feedback into a downloadable PDF report.

## Review workflow

1. Upload a text-based résumé PDF and enter a target job description.
2. Inspect section feedback, keyword signals, and the job-match summary.
3. Export a report from [the app](9_final.py). Treat scores as prompts for revision. Use a synthetic or redacted résumé to try the workflow.

## Run the archived prototype

```sh
python -m pip install -r requirements.txt
python -m streamlit run 9_final.py
```

The app integrates with Gemini. Use your own local credentials and expect to revisit historical model identifiers before running model-backed features.

## Author

Repository maintained by [Suraj Kumar](https://github.com/Suraj-creation), who is credited in the app alongside Mehak, Manish Yadav, Aakash Kumar Kundan, Vinay Gautam, and Khushi Verma.
