# EduSphere - Week 1 Workshop

## Project
A responsive Student Learning Resource Platform made with HTML5 and CSS3.

## Files
- `index.html` - webpage structure and content
- `style.css` - colours, layouts, responsive design and styling

## How to run
1. Extract the project ZIP file.
2. Open the `edusphere_week1` folder in VS Code.
3. Open `index.html` in a browser.
4. For a better development workflow, use the VS Code Live Server extension.

## Before submitting
- Replace `student@example.com` in the footer with your own appropriate contact detail, or remove it.
- Check that the sample video, audio and online images load while connected to the internet.
- Test the page at mobile, tablet and desktop widths.
- Review the comments and make sure you can explain the HTML and CSS.

## GitHub
From inside this project folder, run:

```bash
git init
git add .
git commit -m "Create EduSphere Week 1 workshop website"
git branch -M week1
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin week1
```

If your repository already has a `main` branch and you need to keep it, create the workshop branch with `git checkout -b week1` instead of renaming the current branch.

## College server deployment
Run this command from inside the project folder, replacing YOUR_USERNAME with your college username:

```bash
scp -P 50222 -r . YOUR_USERNAME@fullstack.fmc.edu.np:~/workshops/week1/
```

Follow your college student guide if your server account or folder setup is different.
