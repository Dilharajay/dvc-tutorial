# Part 02 — How to Track Data Files with DVC

Last part I introduced DVC and why it's a must-have tool for machine learning projects. This week we're getting hands-on. I'll show you how to actually track your data files, update them, and roll back to older versions when things go sideways.

If you missed part 1, go check it out first. This post picks up right where that one left off.

## Adding a Data File to DVC

Let's say you have a dataset sitting at `data/dataset.csv`. To start tracking it with DVC, run one command:

```bash
dvc add data/dataset.csv
```

That's it. Behind the scenes, DVC does three things automatically. It moves the actual file into its local cache. It creates a small pointer file called `data/dataset.csv.dvc`. And it adds `data/dataset.csv` to your `.gitignore` so Git never accidentally tries to track the raw data.

Now you commit the pointer file to Git, not the data itself:

```bash
git add data/dataset.csv.dvc data/.gitignore
git commit -m "Track dataset with DVC"
```

Your Git history now has a reference to this exact version of your data. Clean and lightweight.

## Updating Your Dataset

Data changes. Models get retrained. New rows get added. When your dataset gets updated, just run `dvc add` again:

```bash
dvc add data/dataset.csv
git add data/dataset.csv.dvc
git commit -m "Update dataset to v2"
```

DVC stores the new version in its cache and keeps the old one too. Nothing gets overwritten or lost.

## Checking the Status of Your Files

Not sure if your data is in sync with DVC's cache? Run this:

```bash
dvc status
```

If everything matches, you'll see a clean message. If something is out of sync, DVC will tell you exactly what needs attention.

## Rolling Back to a Previous Version

Here's where things get really powerful. Let's say v2 of your dataset made your model worse and you want to go back to v1. You just check out the old Git commit and let DVC restore the data:

```bash
git checkout <commit-hash>
dvc checkout
```

That's all it takes. The exact dataset that existed at that commit gets restored to your working directory. No manual file juggling, no guessing which CSV is which, no headaches.

This is the kind of reproducibility that makes a real difference when you're debugging a model or trying to explain your results to someone else.

## The Mental Model That Makes This Click

Here's the way I like to think about it. Git is the index and DVC is the warehouse. Git keeps track of what should exist and where. DVC handles the heavy lifting of actually storing and retrieving it. The `.dvc` pointer file is the ticket that connects the two.

Once this clicks, the whole workflow starts to feel very natural.

## Up Next in Part 03

In next part I'll cover remote storage. I'll show you how to push your data to S3 or Google Drive so your whole team can pull the exact same datasets regardless of what machine they're on.
