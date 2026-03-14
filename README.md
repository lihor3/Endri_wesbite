# Karaj Lab Website

Professional academic lab website for the Karaj Lab at the University of Toledo.

## Local Preview

Open `index.html` directly in your browser, or use a local server:

```bash
# Python 3
python3 -m http.server 8000

# Then visit http://localhost:8000
```

## Deploy to GitHub Pages (Free Hosting)

Follow these steps to publish your website at `https://yourusername.github.io/karaj-lab/`

### Step 1: Create a GitHub Account (if you don't have one)
Go to [github.com](https://github.com) and sign up.

### Step 2: Create a New Repository
1. Click the **+** button in the top-right → **New repository**
2. Name it `karaj-lab` (or any name you prefer)
3. Set it to **Public**
4. Do **NOT** check "Add a README file" (we already have files)
5. Click **Create repository**

### Step 3: Install Git (if not already installed)
- **Mac**: `brew install git` or download from [git-scm.com](https://git-scm.com)
- **Windows**: Download from [git-scm.com](https://git-scm.com)
- **Linux**: `sudo apt install git`

### Step 4: Push Your Website to GitHub

Open a terminal in the website folder and run:

```bash
# Navigate to your website folder
cd path/to/karaj-lab-website

# Initialize a Git repository
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit - Karaj Lab website"

# Set the main branch
git branch -M main

# Add your GitHub repo as the remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/karaj-lab.git

# Push to GitHub
git push -u origin main
```

### Step 5: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** (gear icon)
3. In the left sidebar, click **Pages**
4. Under "Source," select **Deploy from a branch**
5. Under "Branch," select **main** and folder **/ (root)**
6. Click **Save**

### Step 6: Wait & Visit
- GitHub will build and deploy your site in 1–3 minutes
- Your site will be live at: `https://YOUR_USERNAME.github.io/karaj-lab/`
- A green checkmark will appear in the Actions tab when it's ready

### Custom Domain (Optional)
If you have a custom domain (e.g., `karajlab.com`):
1. In **Settings → Pages**, enter your custom domain
2. Add a `CNAME` file to your repo with your domain name
3. Update your domain's DNS:
   - Add a CNAME record pointing to `YOUR_USERNAME.github.io`
   - Or add A records pointing to GitHub's IPs (see [GitHub docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site))

## Updating the Website

After making changes locally:

```bash
git add .
git commit -m "Update description of changes"
git push
```

GitHub Pages will automatically redeploy within a few minutes.

## File Structure

```
karaj-lab/
├── index.html          # Main HTML file (all sections)
├── style.css           # All styles
├── script.js           # Animations & interactivity
├── README.md           # This file
└── images/
    ├── graphical_abstract.png   # Hero section figure
    ├── figure1.png              # Research card 1
    ├── figure2.png              # Research card 3
    ├── figure3.png              # Research card 2
    ├── figure6.png              # (available for use)
    └── figure7.png              # (available for use)
```

## Customization Notes

- **Colors**: Edit CSS variables at the top of `style.css` (`:root` block)
- **Fonts**: Change Google Fonts imports in `index.html` `<head>` and CSS variables
- **PI Photo**: Replace the placeholder `<div class="pi-photo-placeholder">` with an `<img>` tag
- **Publications**: Add new `<article class="pub-item">` blocks in the publications section
- **People**: Add team member cards as the lab grows
- **Links**: Update Google Scholar, Twitter/X, and email links with real URLs

## License

Research figures are from Karaj, Venkatarangan, Sindi et al. (2026) bioRxiv, 
used under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
