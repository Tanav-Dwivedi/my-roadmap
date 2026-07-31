# Push this repo to GitHub — 2 minutes

## 1. Create the repo on GitHub

Go to [github.com/new](https://github.com/new):

- **Repository name:** `my-roadmap`
- **Description:** `My public 4-month plan: DSA in C++, ML/DL/RAG in Python, 5 shipped projects. Aug–Nov 2026.`
- **Public** ← the whole point is that it's public
- **Do NOT** tick "Add a README" (you already have one)

## 2. Push from your machine

Download this folder, `cd` into it, then:

```bash
git init
git add .
git commit -m "chore: initialise 4-month roadmap"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/my-roadmap.git
git push -u origin main
```

If you haven't configured git yet:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

## 3. Set it up as your daily driver

- **Pin the repo** on your GitHub profile (Profile → Customize your pins)
- **Bookmark it** as your browser homepage — you'll open it without deciding to
- **Issues tab → New issue → Weekly Plan** — this is where the tickable checkboxes live
- Add the repo link to your LinkedIn **Featured** section once Week 2's accountability post goes up

## 4. The daily loop

```bash
# every night, 2 minutes
git add .
git commit -m "day 12: binary search on answers + Pandas groupby"
git push
```

Descriptive commit messages, not `update`. In four months this log is the most honest CV you have.

## 5. Optional — protect the streak

`.github/workflows/` is empty by design. Don't automate commits. A bot-generated green square proves nothing and you'll know it's fake.
