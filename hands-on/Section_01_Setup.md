# Section 1 hands-on: set up the lab

You build in a new folder. Your current `harness-learn` code stays as it is.

## 1. Create the lab

```bash
cd /Users/sourav/Downloads/10_GitHub_Repos/courses
mkdir harness-lab && cd harness-lab
git init -b main
python3.12 -m venv .venv        # any Python 3.10 or newer
source .venv/bin/activate
```

Run every later command from `harness-lab` with the venv active. In each new terminal, set the path to the answer key, because some steps copy data files from it:

```bash
export KEY=/Users/sourav/Downloads/10_GitHub_Repos/courses/harness-course-build
```

## 2. Create the files

**Create `requirements.txt`**

```text
openai>=1.50.0
python-dotenv>=1.0.0
```

**Create `.gitignore`**

```text
.env
.venv/
__pycache__/
*.pyc
.DS_Store
```

**Create `.env.example`**

```text
# Copy to .env and fill in real values. .env is gitignored.
OPENAI_API_KEY=sk-your-key-goes-here
```

```bash
pip install -r requirements.txt
cp ../harness-learn/.env .env    # reuses the OpenAI key you already have
```

## 3. Check

```bash
python -c "
from dotenv import load_dotenv; load_dotenv('.env')
from openai import OpenAI
print(OpenAI().chat.completions.create(model='gpt-4o-mini', messages=[{'role':'user','content':'Reply with: setup works'}]).choices[0].message.content)"
```

Expected: `setup works`. A `401` means the key is wrong. Fix it before you go on.

## 4. What must not work yet

Everything else. There is no program to run.

## Checkpoint

```bash
git status --short        # .env must not be listed
git add -A && git commit -m "section 1: setup" && git tag section-01
```

Next: [Section 2](Section_02_Raw_Model_Call.md) calls the model with no code around it.
