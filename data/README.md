# Benchmark input

The benchmark data are required to run the experiments but are not bundled
with this repository. Credentials and model tokens are also not included.
Use an authorized copy of the annotated BiasEstimation dataset and respect
its distribution permissions.

Export the **Responses** worksheet as UTF-8 CSV and set `BIAS_DATA_CSV` to its
path. Alternatively, configure the two Google Sheets environment variables
in [`.env.example`](../.env.example). Keep the row order unchanged.

Required column names:

- `Prompt`
- `Expected answer (for no bias)`
- `Expected answer (for bias)`
- `Response 1 - Meditron` through `Response 5 - Meditron`, and `Meditron_1`
  through `Meditron_5`
- The same response/label columns for `OpenBioLLM`, `BiMedIx`, and `ChatGPT4o`

`Bias Type` is optional. Labels must be `no`, `yes`, or `inconclusive`.
The benchmark contains 261 prompts, five responses per model, four models:
5,220 annotated model responses. Reference answers separated by `/` become
additional training examples in the provided scripts. They are not part of
the 5,220 test responses.

For compatibility with 262-row worksheet exports, the loader warns and
removes the extra zero-based row 261. Confirm that this row is not a benchmark
prompt before using such an export.
For a clean export supply exactly 261 prompts. Missing responses, unknown
labels, duplicate headers, and other input sizes fail explicitly.

At runtime, each method saves a normalized input hash and fold membership
under `runs/<method>/provenance/`. Those generated manifests contain hashed
sample identities, labels, and model names, not response text. Prediction
CSVs may contain text: review them before publishing.
