# Part 01 - What is DVC and Why You Actually Need It

If you've ever worked on a machine learning project, you've probably run into this problem.

You trained a model last Tuesday. It performed great. Then you updated your dataset, retrained, and now the results are worse. You want to go back to the old data... but it's gone. Overwritten. No trace of it anywhere.

Sound familiar? That's exactly the problem DVC was built to solve.

## So What is DVC?

DVC stands for Data Version Control. Think of it as Git, but for your data files, datasets, and machine learning models. You already use Git to track changes in your code. DVC does the same thing for the large files that Git was never designed to handle.

The two tools work side by side. Git tracks your code and configuration. DVC tracks your data. Together, they give you a complete picture of your project at any point in time.

## Why Can't You Just Use Git for Data?

Great question. Git is amazing for code, but it really struggles with large files. Uploading a 2GB dataset to a GitHub repository is a bad idea. It slows everything down, bloats your repo history, and GitHub will actually reject files over 100MB by default.

DVC gets around this by storing only a small pointer file in Git. The actual data lives somewhere else, either in a local cache on your machine or in cloud storage like S3 or Google Drive. The pointer file tells DVC exactly which version of the data belongs to which Git commit.

## Getting Started Takes Less Than 5 Minutes

Here is all you need to install DVC:

```bash
pip install dvc
```

Then navigate to your project folder and initialize it:

```bash
cd your-project
dvc init
git add .dvc .dvcignore
git commit -m "Initialize DVC"
```

That's it. Your project is now DVC ready.

## What Does This Actually Give You?

Once DVC is set up, you get a few superpowers that make your ML workflow a whole lot more reliable.

You can roll back to any previous version of your data just by checking out an old Git commit and running `dvc checkout`. You can share datasets with teammates without sending around massive zip files. And you can reproduce any experiment from weeks ago with confidence, knowing your code and data are perfectly in sync.

For anyone doing serious data work, this kind of reproducibility is a game changer. It removes the "it worked on my machine" problem and replaces it with a clean, auditable history of everything that happened in your project.

## Coming Up Next...

In Part 2, I'll show you how to actually start tracking your data files with DVC. We'll walk through adding a dataset, updating it, and restoring old versions, all with just a handful of commands.