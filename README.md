# GitLab Access Manager

A simple, single-file web application to add or remove users from GitLab repositories in bulk with support for access expiration dates.

![GitLab Access Manager](https://img.shields.io/badge/GitLab-API-orange?logo=gitlab)
![License](https://img.shields.io/badge/license-MIT-blue)

## ✨ Features

- ✅ **Bulk Operations** - Add or remove users from multiple repositories at once
- ✅ **Access Expiration** - Set expiration dates for temporary access
- ✅ **Flexible Input** - Accepts full URLs, project paths, or numeric IDs
- ✅ **Multiple Access Levels** - Guest, Reporter, Developer, Maintainer, Owner
- ✅ **GitLab.com & Self-Hosted** - Works with both GitLab.com and custom instances
- ✅ **User Search** - Find users by username or email
- ✅ **Single File** - No dependencies, no build process, works offline
- ✅ **Nested Groups** - Handles complex nested group structures automatically

## 🚀 Quick Start

### Prerequisites

You'll need a GitLab Personal Access Token with `api` scope:

1. Go to GitLab → **Settings** → **Access Tokens**
2. Or visit: `https://gitlab.com/-/user_settings/personal_access_tokens`
3. Create a token with the **`api`** scope
4. Copy the token (starts with `glpat-`)

### Local Usage

1. **Download** the `gitlab-access-manager.html` file
2. **Double-click** to open it in your browser
3. Fill in your details and go!

No installation, no server, no hassle.

## 📖 How to Use

### Step-by-Step Guide

1. **Enter GitLab URL**
   - For GitLab.com: `https://gitlab.com` (default)
   - For self-hosted: `https://your-gitlab-instance.com`

2. **Paste Access Token**
   - Your personal access token with `api` scope
   - The token is only used in your browser, never sent elsewhere

3. **Choose Action**
   - **Add User**: Grant access to repositories
   - **Remove User**: Revoke access from repositories

4. **Enter User Identifier**
   - Username: `john.doe`
   - Or email: `john@example.com`

5. **Set Access Level** (when adding):
   - **Guest (10)**: Can view issues and comments
   - **Reporter (20)**: Can view code and issues
   - **Developer (30)**: Can push code and create merge requests
   - **Maintainer (40)**: Can manage repository settings
   - **Owner (50)**: Full administrative access

6. **Set Expiration Date** (optional, when adding):
   - Choose a date when access should automatically expire
   - Leave blank for permanent access

7. **List Repositories** (one per line):
   ```
   mygroup/myproject
   https://gitlab.com/company/frontend
   https://gitlab.com/company/projects/client/backend
   12345
   ```

8. **Click the button** and watch it work!

## 📝 Repository Format Examples

The app accepts multiple formats:

```
# Simple path
mygroup/myproject

# Full URL
https://gitlab.com/mygroup/myproject

# Nested groups (multiple levels)
https://gitlab.com/company/projects/client/gs-casino/backend

# Numeric project ID
12345

# Mix and match
mygroup/project1
https://gitlab.com/othergroup/project2
67890
```

## 🌐 Deployment Options

### Option 1: Netlify Drop (Easiest - 10 seconds)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the HTML file
3. Instant deployment! ✨

### Option 2: Vercel (2 minutes)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel gitlab-access-manager.html
```

### Option 3: GitHub Pages (Free Forever)

1. Create a new GitHub repository
2. Upload `gitlab-access-manager.html`
3. **Rename it to `index.html`**
4. Go to **Settings → Pages**
5. Select **main branch** as source
6. Your app will be at `https://yourusername.github.io/repo-name`

### Option 4: Railway

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

### Option 5: Local Server

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000/gitlab-access-manager.html`

## 🔒 Security Notes

**Important Security Considerations:**

- ✅ Your access token is processed **entirely in the browser**
- ✅ No data is sent to any third-party servers
- ✅ The app makes direct API calls to GitLab from your browser
- ⚠️ Never commit access tokens to git repositories
- ⚠️ For production use, consider building a backend API to handle tokens securely
- ⚠️ Use expiration dates for temporary access to minimize security risks

## 🛠️ Troubleshooting

### "Failed to find user"
- ✓ Check the username/email is correct
- ✓ Ensure your token has `read_api` or `api` scope
- ✓ Verify the user exists in your GitLab instance

### "Failed to add user"
- ✓ User might already be a member (check repository members)
- ✓ Ensure you have Maintainer or Owner permissions on the repository
- ✓ Verify the repository path/URL is correct

### "Project not found" or 404 errors
- ✓ Check the repository URL or path is correct
- ✓ Ensure you have access to view the repository
- ✓ For nested groups, try using the full URL instead of the path
- ✓ Or use the numeric project ID (found in Settings → General)

### CORS Errors
- ✓ This shouldn't happen with gitlab.com
- ✓ For self-hosted GitLab, ensure CORS is properly configured in admin settings

## 💡 Tips & Tricks

### Finding Project ID
If you're having issues with nested groups:
1. Go to your GitLab project
2. Click **Settings → General**
3. Look for **Project ID** (numeric)
4. Use this number instead of the path

### Bulk Operations
You can add or remove a user from hundreds of repositories at once:
```
repo1
repo2
repo3
...
repo100
```

### Access Expiration Best Practices
- Use expiration for **contractors** or **temporary team members**
- Set **90-day expiration** for external collaborators
- Use **permanent access** only for core team members
- Review and renew access regularly

### Managing Multiple Teams
Create different tokens for different teams:
- **Team A Token**: Only has access to Team A repos
- **Team B Token**: Only has access to Team B repos

## 🎯 Use Cases

### Onboarding New Team Members
```
Action: Add User
User: jane.doe
Access Level: Developer
Expiration: (leave blank)
Repos: 
  team/frontend
  team/backend
  team/mobile-app
```

### Adding Temporary Contractor
```
Action: Add User
User: contractor@external.com
Access Level: Developer
Expiration: 2026-05-01
Repos:
  project/module-x
  project/module-y
```

### Offboarding Team Members
```
Action: Remove User
User: john.smith
Repos:
  team/frontend
  team/backend
  team/infrastructure
  team/docs
```

### Grant Access to Specific Feature Branch
```
Action: Add User
User: designer@company.com
Access Level: Reporter
Expiration: 2026-03-15
Repos:
  product/new-feature
```

## 🐳 Docker Deployment

Create `Dockerfile`:
```dockerfile
FROM nginx:alpine
COPY gitlab-access-manager.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Build and run:
```bash
docker build -t gitlab-manager .
docker run -p 8080:80 gitlab-manager
```

Access at `http://localhost:8080`

## 📋 Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- GitLab Personal Access Token with `api` scope
- Internet connection (to access GitLab API)

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Share improvements

## 📄 License

MIT License - Feel free to modify and use as needed!

## 🙏 Acknowledgments

Built with:
- Vanilla JavaScript (no frameworks!)
- Tailwind CSS (via CDN)
- GitLab API v4

## 📞 Support

If you encounter issues:
1. Check the browser console (F12) for error messages
2. Verify your GitLab token has the correct permissions
3. Ensure the repository paths/URLs are correct
4. Try using numeric project IDs for complex nested groups

## 🔄 Changelog

### v2.0 (Latest)
- ✨ Added access expiration date support
- ✨ Improved handling of nested group structures
- ✨ Auto-fetch numeric project IDs for reliability
- 🐛 Fixed URL encoding issues with deep nested paths

### v1.0
- 🎉 Initial release
- ✅ Basic add/remove user functionality
- ✅ Multiple access level support
- ✅ Bulk repository operations

---

**Made with ❤️ for GitLab users who need to manage access at scale**
