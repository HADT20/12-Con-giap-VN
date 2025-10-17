# 📁 Cấu Trúc Dự Án

## 🎯 Tổng Quan

Dự án này bao gồm **2 phần chính**:

1. **TypeScript Library** - Thư viện npm để sử dụng trong các dự án JavaScript/TypeScript
2. **Web Application** - Ứng dụng web hiển thị 12 con giáp Việt Nam

---

## 📂 Cấu Trúc Thư Mục

```
vietnamese-zodiac-signs/
├── src/                    # Source code TypeScript
│   ├── __tests__/         # Unit tests
│   ├── index.ts           # Entry point
│   ├── types.ts           # Type definitions
│   └── zodiac.ts          # Core logic
│
├── dist/                   # Compiled JavaScript (generated)
│   ├── index.js
│   ├── index.d.ts
│   ├── types.js
│   ├── types.d.ts
│   ├── zodiac.js
│   └── zodiac.d.ts
│
├── node_modules/           # Dependencies (generated)
│
├── index.html              # Web application (standalone)
├── example.js              # Example usage of the library
│
├── package.json            # NPM configuration
├── package-lock.json       # NPM lock file
├── tsconfig.json           # TypeScript configuration
├── jest.config.js          # Jest testing configuration
│
├── robots.txt              # SEO - Search engine rules
├── sitemap.xml             # SEO - Sitemap
│
├── README.md               # Documentation
├── LICENSE                 # MIT License
└── .gitignore              # Git ignore rules
```

---

## 📦 Các File Chính

### **1. TypeScript Library**

#### `src/index.ts`
- Entry point của thư viện
- Export tất cả functions và types

#### `src/zodiac.ts`
- Core logic để tính toán con giáp
- Các functions chính:
  - `getZodiacSign(year)` - Lấy thông tin con giáp
  - `getZodiacAnimal(year, options)` - Lấy tên con giáp
  - `getYearsForAnimal(animal, start, end)` - Tìm các năm của con giáp
  - `isAnimalYear(year, animal)` - Kiểm tra năm có phải con giáp

#### `src/types.ts`
- Type definitions và enums
- `VietnameseZodiacAnimal` enum
- `EnglishZodiacAnimal` enum
- `ZodiacSign` interface
- `ZodiacOptions` interface

#### `src/__tests__/`
- Unit tests với Jest
- Coverage > 90%

---

### **2. Web Application**

#### `index.html`
- Ứng dụng web standalone (single file)
- Tất cả HTML, CSS, JavaScript trong 1 file
- Features:
  - ✅ Hiển thị 12 con giáp với icon
  - ✅ Click để xem chi tiết
  - ✅ Dark/Light mode toggle
  - ✅ Responsive design
  - ✅ LocalStorage persistence
  - ✅ Modal với thông tin chi tiết

---

### **3. Configuration Files**

#### `package.json`
- NPM package configuration
- Scripts:
  - `npm run build` - Compile TypeScript
  - `npm test` - Run tests
  - `npm run test:coverage` - Run tests with coverage
  - `npm run lint` - Run ESLint
  - `npm run lint:fix` - Fix ESLint errors

#### `tsconfig.json`
- TypeScript compiler configuration
- Target: ES2020
- Module: CommonJS
- Output: dist/

#### `jest.config.js`
- Jest testing configuration
- Preset: ts-jest
- Coverage thresholds

---

### **4. SEO Files**

#### `robots.txt`
- Search engine crawling rules
- Allow all bots
- Sitemap reference

#### `sitemap.xml`
- XML sitemap for search engines
- Update domain before deployment

---

## 🚀 Cách Sử Dụng

### **A. Sử dụng như TypeScript Library**

```bash
# Install dependencies
npm install

# Build library
npm run build

# Run tests
npm test

# Use in your project
npm install vietnamese-zodiac-signs
```

```typescript
import { getZodiacSign } from 'vietnamese-zodiac-signs';

const zodiac = getZodiacSign(1990);
console.log(zodiac); // { vietnamese: 'Ngọ', english: 'Horse', ... }
```

---

### **B. Sử dụng Web Application**

#### **Local Development:**
```bash
# Open index.html in browser
open index.html
# or
start index.html
```

#### **Deploy to Hosting:**
1. Upload `index.html` to hosting
2. Upload `robots.txt` (optional)
3. Upload `sitemap.xml` (optional, update domain first)
4. Access via domain

---

## 🧹 Files Đã Xóa (Cleanup)

Các file/thư mục sau đã được xóa để dọn dẹp:

- ❌ `coverage/` - Test coverage reports
- ❌ `uploads/` - Temporary upload files
- ❌ `public/` - Duplicate files (đã merge vào index.html)
- ❌ `CLEANUP_REPORT.md` - Temporary documentation
- ❌ `DEPLOYMENT_GUIDE.md` - Temporary documentation
- ❌ `FINAL_SUMMARY.md` - Temporary documentation
- ❌ `HOSTING_READY.md` - Temporary documentation
- ❌ `PROJECT_STATUS.md` - Temporary documentation
- ❌ `QUICK_START.md` - Temporary documentation
- ❌ `SUMMARY.md` - Temporary documentation
- ❌ `UPLOAD_INSTRUCTIONS.txt` - Temporary documentation
- ❌ `create-upload-package.bat` - Build script
- ❌ `create-upload-package.sh` - Build script

---

## 📝 Development Workflow

### **1. Thêm Feature Mới**
```bash
# 1. Edit source code
vim src/zodiac.ts

# 2. Add tests
vim src/__tests__/zodiac.test.ts

# 3. Run tests
npm test

# 4. Build
npm run build

# 5. Test example
node example.js
```

### **2. Update Web App**
```bash
# 1. Edit index.html
vim index.html

# 2. Open in browser
open index.html

# 3. Test features
# - Dark/Light mode
# - Click con giáp
# - Modal display
# - Responsive design
```

---

## ✅ Checklist Deploy

### **Library (NPM)**
- [ ] Run tests: `npm test`
- [ ] Build: `npm run build`
- [ ] Update version in `package.json`
- [ ] Publish: `npm publish`

### **Web App (Hosting)**
- [ ] Test locally: Open `index.html`
- [ ] Update domain in `sitemap.xml`
- [ ] Upload `index.html` to hosting
- [ ] Upload `robots.txt` (optional)
- [ ] Upload `sitemap.xml` (optional)
- [ ] Test live site

---

## 🎉 Kết Luận

Dự án đã được dọn dẹp và tổ chức lại:
- ✅ Code sạch sẽ, dễ maintain
- ✅ Cấu trúc rõ ràng
- ✅ Documentation đầy đủ
- ✅ Ready for deployment
- ✅ Ready for npm publish

**Happy Coding! 🚀**

