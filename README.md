# Create a comprehensive README file with instructions
readme = '''# Data Analytics Portfolio Website

This is your complete portfolio website showcasing your data analytics skills with SQL, Power BI, and Excel projects.

## 📁 Files Included

- `index.html` - Main portfolio homepage
- `project-sql.html` - SQL E-commerce Analysis project page
- `project-powerbi.html` - Power BI Dashboard project page
- `project-excel.html` - Excel Sales Analysis project page

## 🚀 How to Deploy to GitHub Pages

### Step 1: Upload Files to Your Repository
1. Go to https://github.com/rokiib/rokiib.github.io
2. Click "Add file" → "Upload files"
3. Drag and drop all 4 HTML files
4. Scroll down and click "Commit changes"

### Step 2: Enable GitHub Pages
1. Go to your repository Settings
2. Click on "Pages" in the left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Your site will be live at: https://rokiib.github.io

## 🎨 How to Customize Your Portfolio

### Change Your Profile Image
**Line to find:** Search for `<img src="https://rokiib.github.io/assets/hero.png"`
**What to change:** Replace the URL with your own image URL or local file path

### Update Project Images
Each project has a placeholder image. Search for:
- **SQL Project:** Look for `https://images.unsplash.com/photo-1551288049-bebda4e38f71`
- **Power BI Project:** Look for dashboard preview image
- **Excel Project:** Look for Excel dashboard preview

**How to replace:**
1. Upload your project screenshots to your repository in an `assets` or `images` folder
2. Replace the image URLs with: `assets/your-image-name.png`

### Add Your Actual Project Code

#### For SQL Project (project-sql.html):
1. Open `project-sql.html`
2. Find the `<code>` sections
3. Replace the sample SQL queries with your actual queries
4. Update the findings and metrics with your real data

#### For Power BI Project (project-powerbi.html):
1. Replace the dashboard preview image with a screenshot of your Power BI dashboard
2. Update the DAX formulas with your actual measures
3. Change the KPI metrics to match your dashboard

#### For Excel Project (project-excel.html):
1. Upload a screenshot of your Excel dashboard
2. Replace the Excel formulas with your actual formulas
3. Update the impact metrics with your real results

### Link to GitHub Repositories
Search for: `<a href="#"`
Replace `#` with your actual GitHub repository URLs where you've uploaded:
- SQL scripts and queries
- Power BI .pbix files
- Excel workbooks

### Update Contact Information
All contact info is already filled in from your current website:
- Email: rokibchi@gmail.com
- WhatsApp: +880 1866 607355
- LinkedIn: https://www.linkedin.com/in/rokiib

## 🔧 Easy Customization Guide

### Change Colors
The primary color is **#48B3AF** (teal). To change it:
1. Search for `#48B3AF` in each file
2. Replace with your preferred color (e.g., `#3498db` for blue)

### Update Project Titles
1. Open each project file
2. Search for the `<h1>` tag in the hero section
3. Change the project name

### Modify Skills
In `index.html`, find the Skills section and:
- Add new skills by copying the skill item format
- Remove skills you don't have
- Reorder skills by importance

### Update Experience Section
Your current experience is already included. To add new jobs:
1. Copy one of the job card blocks
2. Paste it at the top of the experience section
3. Update the title, company, dates, and description

## 📝 Adding More Projects

To add a 4th project:
1. Copy `project-sql.html`
2. Rename it to `project-4.html`
3. Update all content (title, images, code, findings)
4. In `index.html`, find the Projects section
5. Copy one of the project cards
6. Update the link to point to `project-4.html`

## ✅ What's Already Set Up

✓ Responsive design (works on mobile, tablet, desktop)
✓ Smooth scrolling navigation
✓ Professional styling with your teal color scheme
✓ All your current experience and skills
✓ Contact section with working links
✓ Footer with copyright
✓ Modern card designs with hover effects

## 🎯 Next Steps

1. **Replace placeholder images** with your actual project screenshots
2. **Update project details** with your real data and findings
3. **Add GitHub repository links** for each project
4. **Upload your resume PDF** and link it to the Resume button
5. **Take screenshots** of your SQL queries, Power BI dashboards, and Excel workbooks
6. **Test all links** to make sure they work

## 💡 Pro Tips

### For SQL Project:
- Include 3-5 of your best queries
- Show different SQL techniques (CTEs, window functions, joins)
- Explain the business problem each query solves

### For Power BI Project:
- Take a full-dashboard screenshot
- Highlight 3-4 key DAX measures
- Explain the business impact

### For Excel Project:
- Show your dashboard with charts visible
- Include 4-5 useful formulas you created
- Mention specific features (pivot tables, conditional formatting)

## 🆘 Need Help?

If you encounter issues:
1. Make sure all files are in the root of your repository (not in a folder)
2. Check that file names match exactly (case-sensitive)
3. Wait 5-10 minutes after uploading for GitHub Pages to update
4. Clear your browser cache if changes don't appear

## 📸 Remember to Replace These Images:

1. Hero section profile image
2. Project 1 thumbnail and detail images
3. Project 2 thumbnail and detail images  
4. Project 3 thumbnail and detail images

Upload your images to a folder like `assets/` or `images/` in your repository, then update the image paths.

---

**Good luck with your portfolio! 🚀**

Remember: This portfolio showcases your journey from customer service to data analytics. 
Your unique background is a strength - highlight how you understand business operations 
AND can analyze data to drive decisions.
'''

with open('README.md', 'w', encoding='utf-8') as f:
    f.write(readme)

print("\n✅ README.md created with detailed instructions!")
print("\n" + "="*60)
print("COMPLETE PACKAGE READY FOR DEPLOYMENT!")
print("="*60)