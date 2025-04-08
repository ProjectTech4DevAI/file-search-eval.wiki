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

### Kunji phase data

Kunji data is split across two Github repositories differentiated by phase:

1. [Phase 1](https://github.com/ProjectTech4DevAI/veddis-eval-data)
2. [Phase 2: Haryana](https://github.com/ProjectTech4DevAI/kunji-haryana-data)

They have the same structure, so using either can be reduced to
variable naming. For this example:

```bash
KUNJI_DATA=veddis-eval-data
# KUNJI_DATA=kunji-haryana-data # also valid, for Phase 2 Haryana data
```

From there we can clone the repository and run the scripts:

```bash
git clone https://github.com/ProjectTech4DevAI/${KUNJI_DATA}.git
gt="-g $KUNJI_DATA/assessments/correct"
./bin/run-prompts.sh $gt -p $KUNJI_DATA/prompts -d $KUNJI_DATA/docs \
    | ./bin/run-evals.sh $gt -u $KUNJI_DATA/prompts/user > evaluations.jsonl
```
