# Setting up Git, Go, and Hugo for illuminaite-academy.github.io

## 1. Install Git, Go, and Hugo

### For Windows (using Chocolatey):
```
choco install git
choco install golang
choco install hugo-extended
```

### For macOS (using Homebrew):
```
brew install git
brew install go
brew install hugo
```

## 2. Fork the Repository

1. Go to https://github.com/illuminaite-academy/illuminaite-academy.github.io in your web browser
2. Click the "Fork" button in the top-right corner to create a copy in your GitHub account

## 3. Clone the Forked Repository and Update Submodules

Replace `<your-username>` with your GitHub username:

```
git clone https://github.com/<your-username>/illuminaite-academy.github.io.git
cd illuminaite-academy.github.io
git submodule update --init --recursive
```

## 4. Create a New Blog Post

```
hugo new content/blog/my-new-post.md
```

## 5. Edit the New Blog Post

Open the newly created file (`content/blog/my-new-post.md`) in your preferred text editor. Add your content below the front matter.

## 6. Stage the New Blog Post

```
git add content/blog/my-new-post.md
```

## 7. Commit the Changes

```
git commit -m "Added new blog post: My New Post"
```
Replace "My New Post" with a brief, descriptive title of your blog post.

## 8. Push the Changes to Your Fork

```
git push origin main
```
Note: If your default branch is named differently (e.g., "master" instead of "main"), use that name instead.

## 9. Create a Pull Request

1. Go to your fork on GitHub (https://github.com/<your-username>/illuminaite-academy.github.io)
2. Click on the "Pull requests" tab
3. Click the "New pull request" button
4. Ensure the base repository is set to "illuminaite-academy/illuminaite-academy.github.io" and the base branch is "main"
5. Ensure the head repository is set to your fork and the compare branch is "main"
6. Click "Create pull request"
7. Add a title and description for your pull request, explaining the changes you've made
8. Click "Create pull request" again to submit

Congratulations! You've now set up your environment, created a new blog post, and submitted a pull request to the illuminaite-academy.github.io repository.