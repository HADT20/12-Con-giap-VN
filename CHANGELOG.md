# Changelog

## [1.1.1] - 2025-01-17

### 🎨 UI/UX Improvements
- Redesigned modal close button (smaller, positioned at bottom-right)
- Removed top-right close button (×) from modal header
- Improved modal footer layout with better spacing
- Enhanced button hover effects with smooth animations

### 🧹 Code Cleanup
- Removed unnecessary files and directories:
  - `coverage/` - Test coverage reports
  - `uploads/` - Temporary upload files
  - `public/` - Duplicate files (merged into index.html)
  - Multiple temporary markdown documentation files
  - Build scripts (create-upload-package.bat/sh)
- Consolidated web app into single `index.html` file
- Updated `.gitignore` with better rules

### 📁 Project Structure
- Added `PROJECT_STRUCTURE.md` - Comprehensive project documentation
- Added `robots.txt` - SEO optimization
- Added `sitemap.xml` - SEO optimization
- Simplified directory structure for better maintainability

### 🐛 Bug Fixes
- Fixed modal close button styling issues
- Improved CSS specificity with !important flags where needed
- Fixed button width and positioning

---

## [1.1.0] - Previous Version

### Features
- TypeScript library for Vietnamese zodiac signs
- Web application with dark/light mode
- Responsive design
- LocalStorage persistence
- Comprehensive unit tests

---

## Future Plans

### Planned Features
- [ ] Add English language support for web app
- [ ] Add year input for zodiac lookup
- [ ] Add compatibility checker (two zodiac signs)
- [ ] Add more detailed personality descriptions
- [ ] Add lucky numbers and colors
- [ ] Add share functionality
- [ ] Add print-friendly view

### Technical Improvements
- [ ] Add CI/CD pipeline
- [ ] Add automated testing
- [ ] Add performance monitoring
- [ ] Optimize bundle size
- [ ] Add PWA support
- [ ] Add offline mode

---

**Note:** This project follows [Semantic Versioning](https://semver.org/).

