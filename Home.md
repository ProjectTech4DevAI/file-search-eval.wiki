Welcome to the prompt wiki!

## Examples

These are example of how to use this platform with datasets currently
in Tech4Dev workspace. Throughout, we assume

1. You are in eval data directory:

   ```bash
   git clone https://github.com/ProjectTech4DevAI/file-search-eval.git
   cd file-search-eval
   ```

2. You have followed the general setup [described in the README](https://github.com/ProjectTech4DevAI/file-search-eval#setup)

### Kunji phase 1 data

```bash
git clone https://github.com/ProjectTech4DevAI/veddis-eval-data.git
./bin/run-prompts.sh \
    -p veddis-eval-data/prompts \
    -d veddis-eval-data/docs \
    -g veddis-eval-data/assessments/correct \
    | ./bin/run-evals.sh \
	  -g veddis-eval-data/assessments/correct > evaluations.jsonl
```

### Kunji phase 2 data (Haryana)

```bash
git clone https://github.com/ProjectTech4DevAI/kunji-haryana-data
./bin/run-prompts.sh \
    -p veddis-eval-data/prompts \
    -d veddis-eval-data/docs \
    -g veddis-eval-data/assessments/correct \
    | ./bin/run-evals.sh \
	  -g veddis-eval-data/assessments/correct > evaluations.jsonl
```