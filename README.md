# AI PM Syllabus

AI Product Manager syllabus: product sense, ML/LLM fluency, evals, agents, strategy and forward-deployed PM — topic-by-topic lessons.

Live site: https://atharvagondkar.github.io/ai-pm-syllabus/

## Build locally

```bash
python3 build_site.py --clean
python3 -m http.server -d _site 8080
```

No dependencies. Content lives in `content/*.md` (front matter: title, group, order).

## Publishing

GitHub Pages deploys from branch `main`, folder `/docs` (free branch deploy).
After editing `content/*.md`, rebuild and sync the static output before pushing:

```bash
python3 build_site.py --clean
rsync -a --delete _site/ docs/
```
