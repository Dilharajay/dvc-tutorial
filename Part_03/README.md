# Part 3 — Sharing Data with Your Team Using DVC Remote Storage

We've made it to part 3. If you've been following along, you now know what DVC is and how to track data files locally. But here's the thing. All of that is still just living on your machine.

What happens when a teammate clones your repo and tries to run your code? The data isn't there. Git doesn't have it. And without it, nothing works.

That's where DVC remotes come in. A remote is just a storage location in the cloud where DVC pushes your data so anyone on your team can pull it down. This week I'll walk you through setting up two of the most popular options: Amazon S3 and Google Drive.

## The Concept in One Sentence

A DVC remote works exactly like a Git remote. Instead of pushing code to GitHub, you push data to S3 or Google Drive. Your teammates pull it from there.

## Setting Up Amazon S3

First, install DVC with S3 support:

```bash
pip install "dvc[s3]"
```

Make sure your AWS credentials are configured on your machine. If you haven't done that yet, the quickest way is:

```bash
aws configure
```

Then add your S3 bucket as a DVC remote:

```bash
dvc remote add -d myremote s3://your-bucket-name/dvc-store
```

The `-d` flag sets this as the default remote so you don't have to specify it every time you push or pull. Commit the config so your team gets the same remote settings:

```bash
git add .dvc/config
git commit -m "Add S3 remote storage"
```

## Setting Up Google Drive

If S3 is overkill for your project, Google Drive is a great free alternative. Install DVC with Drive support:

```bash
pip install "dvc[gdrive]"
```

Create a folder in your Google Drive. Grab the folder ID from the URL. It's the long string of characters at the end of the address bar when you have the folder open. Then add it as a remote:

```bash
dvc remote add -d myremote gdrive://your-google-drive-folder-id
```

The first time you push, DVC will open a browser window to authenticate with your Google account. After that, it's fully automated.

## Pushing and Pulling Data

Once your remote is set up, pushing your cached data is one command:

```bash
dvc push
```

Your teammate clones the Git repo and pulls the data in two steps:

```bash
git clone https://github.com/your-username/your-project.git
cd your-project
dvc pull
```

They get the exact dataset that matches the current Git commit. No shared drives, no Slack messages with download links, no mismatched file versions.

## Why This Changes the Team Dynamic

Before DVC, sharing data across a team was messy. Someone had the "right" version of the dataset on their laptop. Reproducing results meant tracking them down and hoping they hadn't deleted it.

With DVC remotes, the dataset becomes part of the project, just like the code. Every commit in Git can be tied to a specific version of the data in remote storage. Onboarding a new teammate takes minutes instead of hours.

## Wrapping Up the Series

Over the past three lessons, we went from understanding what DVC is, to tracking files locally, to sharing data across a whole team. That's a complete foundation for reproducible ML workflows.

If this series was helpful, I'd love to hear how you're using DVC in your own projects. And if you want to go deeper, check out the official DVC docs at dvc.org for pipelines, experiment tracking, and more.
