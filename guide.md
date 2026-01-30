# 🎨 GitHub Profile README Template - Setup Guide

## 📋 Table of Contents
- [Quick Start](#quick-start)
- [Step-by-Step Setup](#step-by-step-setup)
- [Customization Guide](#customization-guide)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)
- [Optional Enhancements](#optional-enhancements)

---

## 🚀 Quick Start

1. **Create a special repository**
   - Create a new repository with your GitHub username (e.g., if your username is `johndoe`, create a repository named `johndoe`)
   - This must be a **public** repository
   - Initialize it with a README.md

2. **Copy the template**
   - Copy the entire content from `README.md` template
   - Replace it in your special repository's README.md

3. **Customize your profile**
   - Replace `YOUR_USERNAME` with your actual GitHub username
   - Update personal information
   - Add your projects, skills, and social links

---

## 📝 Step-by-Step Setup

### Step 1: Replace ALL Placeholders

Search and replace these throughout the file:

| Placeholder | Replace With | Example |
|------------|--------------|---------|
| `YOUR_USERNAME` | Your GitHub username | `johndoe` |
| `Your Name` | Your actual name | `John Doe` |
| `Your City, Country` | Your location | `San Francisco, USA` |
| `your.email@example.com` | Your email | `john@example.com` |
| `yourportfolio.com` | Your portfolio URL | `johndoe.dev` |
| `yourblog.com` | Your blog URL | `blog.johndoe.dev` |

### Step 2: Update Social Media Links

Replace these with your actual profile links:

```markdown
- LinkedIn: https://linkedin.com/in/YOUR_USERNAME
- Twitter: https://twitter.com/YOUR_USERNAME
- Dev.to: https://dev.to/YOUR_USERNAME
- Medium: https://medium.com/@YOUR_USERNAME
- Stack Overflow: YOUR_STACK_OVERFLOW_ID
- Spotify: YOUR_SPOTIFY_ID
```

### Step 3: Customize Your Tech Stack

Edit the badges section to reflect YOUR actual skills. Remove technologies you don't use and add ones you do:

**Available Badge Colors:**
- Blue: `0077B5`, `3178C6`, `007396`
- Green: `339933`, `00ADD8`, `47A248`
- Red: `DC382D`, `E34F26`
- Purple: `7B42BC`, `412991`
- Orange: `FF6C37`, `F7DF1E`

**Badge Template:**
```markdown
![Technology Name](https://img.shields.io/badge/-Technology_Name-COLOR_CODE?style=for-the-badge&logo=technology-logo&logoColor=white)
```

Find more logos at: https://simpleicons.org/

### Step 4: Add Your Featured Projects

Update the projects table with YOUR actual projects:

```markdown
### 🚀 [Your Project Name](https://github.com/YOUR_USERNAME/your-repo)
![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/your-repo?style=social)
![Forks](https://img.shields.io/github/forks/YOUR_USERNAME/your-repo?style=social)

**Description:** What does your project do?

**Tech Stack:** `Tech1` `Tech2` `Tech3`
```

### Step 5: Update Personal Information

Customize these sections with your own information:

1. **About Me Section** - Update the `whoAmI` object
2. **Current Focus & Goals** - Set your actual goals
3. **Fun Facts** - Add your own personality
4. **Blog Posts** - Link to your actual blog posts

---

## 🎨 Customization Guide

### Change Color Themes

The template uses the `tokyonight` theme. You can change it to:

- `dark`, `radical`, `merko`, `gruvbox`, `tokyonight`
- `onedark`, `cobalt`, `synthwave`, `highcontrast`, `dracula`

Replace `theme=tokyonight` with your preferred theme in all stat cards.

### Modify Layout

**Change Stats Card Height:**
```markdown
<img height="180em" src="..."/>  <!-- Change 180 to your preferred height -->
```

**Single Row Layout:**
```markdown
<div align="center">
<img src="..." />
<img src="..." />
</div>
```

**Two Column Layout:**
```markdown
<table>
<tr>
<td width="50%">Content 1</td>
<td width="50%">Content 2</td>
</tr>
</table>
```

---

## 🔥 Advanced Features

### 1. GitHub Contribution Snake Animation

**Setup:**
1. Create `.github/workflows/snake.yml` in your repository
2. Add this code:

```yaml
name: Generate Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark
      - uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

3. Enable GitHub Actions in your repository
4. Run the workflow manually first

### 2. Spotify Now Playing

**Setup:**
1. Visit https://novatorem-YOUR_USERNAME.vercel.app/
2. Deploy your own instance on Vercel
3. Connect your Spotify account
4. Update the widget URL in your README

### 3. Automatic Blog Post Updates

**Setup:**
1. Install the [blog-post-workflow](https://github.com/gautamkrishnar/blog-post-workflow)
2. Create `.github/workflows/blog-post-workflow.yml`
3. Add your RSS feed URL
4. Posts will update automatically

### 4. WakaTime Coding Stats

**Setup:**
1. Sign up at https://wakatime.com/
2. Install WakaTime plugin in your IDE
3. Get your API key
4. Add to your README:

```markdown
[![WakaTime Stats](https://github-readme-stats.vercel.app/api/wakatime?username=YOUR_WAKATIME_USERNAME)](https://github.com/anuraghazra/github-readme-stats)
```

---

## 🐛 Troubleshooting

### Issue: Stats Cards Not Loading

**Solution:**
- Make sure your repository is public
- Check if your username is correct
- Wait a few minutes for cache to clear
- Try using `&cache_seconds=1800` parameter

### Issue: Badges Not Showing

**Solution:**
- Verify logo names at https://simpleicons.org/
- Use lowercase for logo names
- Replace spaces with hyphens (e.g., `visual-studio-code`)

### Issue: Snake Animation Not Working

**Solution:**
- Enable GitHub Actions in your repository settings
- Check if the workflow file is in `.github/workflows/`
- Ensure `GITHUB_TOKEN` has proper permissions
- Run the workflow manually first

### Issue: Profile Not Updating

**Solution:**
- Clear your browser cache
- Wait 5-10 minutes for GitHub to update
- Check if the repository name matches your username exactly
- Ensure the repository is public

---

## ✨ Optional Enhancements

### Add More Stats

```markdown
<!-- Commit Stats -->
![](https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=radical)

<!-- Language Stats -->
![](https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact)

<!-- Contribution Stats -->
![](https://github-readme-streak-stats.herokuapp.com/?user=YOUR_USERNAME&theme=dark)
```

### Add Visitor Counter

```markdown
![Visitor Count](https://profile-counter.glitch.me/YOUR_USERNAME/count.svg)
```

### Add GitHub Activity

```markdown
<!--START_SECTION:activity-->
<!--END_SECTION:activity-->
```

Then use [github-activity-readme](https://github.com/jamesgeorge007/github-activity-readme)

### Add Achievements

```markdown
![Achievements](https://github-profile-trophy.vercel.app/?username=YOUR_USERNAME&theme=darkhub)
```

---

## 🎯 Pro Tips

1. **Keep it Updated**: Regularly update your featured projects and achievements
2. **Be Authentic**: Show your personality and what makes you unique
3. **Use High-Quality Projects**: Only showcase your best work
4. **Optimize for Mobile**: Test how your profile looks on mobile devices
5. **Add Visual Interest**: Use a mix of text, images, and stats
6. **Tell Your Story**: Let people know what you're passionate about
7. **Make it Scannable**: Use headers and sections to organize content
8. **Include CTAs**: Make it easy for people to connect with you

---

## 📚 Additional Resources

- [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats)
- [Shields.io Badges](https://shields.io/)
- [Simple Icons](https://simpleicons.org/)
- [Readme Typing SVG](https://github.com/DenverCoder1/readme-typing-svg)
- [GitHub Profile README Generator](https://rahuldkjain.github.io/gh-profile-readme-generator/)

---

## 🤝 Contributing

Found a bug or have a suggestion? Feel free to:
- Open an issue
- Submit a pull request
- Share your customized version

---

## 📄 License

This template is free to use, modify, and distribute. No attribution required, but appreciated!

---

<div align="center">

**Made with ❤️ for the GitHub Community**

![GitHub Stars](https://img.shields.io/github/stars/YOUR_USERNAME/YOUR_USERNAME?style=social)

</div>