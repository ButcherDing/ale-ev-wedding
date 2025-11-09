# 📝 Wedding Website Customization Checklist

## ✅ Quick Setup Tasks

### 1. Add Partner Name
Replace `[Name]` or `[Partner Name]` in these files:
- [ ] `src/wedding-data.ts` (line 3)
- [ ] `src/components/Header.astro` (line 31)
- [ ] `src/components/Footer.astro` (line 14)
- [ ] `src/layouts/Layout.astro` (line 8)

**Quick find & replace:** Search for `[Name]` across all files

### 2. Add Your Wedding Photo
- [ ] Save your cliff photo as `hero-photo.jpg`
- [ ] Place it in the `/public/` folder
- [ ] Delete `PLACE_WEDDING_PHOTO_HERE.md` after adding photo

### 3. Add "Where to Stay" Information
- [ ] Edit `src/components/MontrealInfo.astro`
- [ ] Find the "Where to Stay / Neighbourhoods" section
- [ ] Replace the placeholder text with your accommodation recommendations

### 4. Optional: Replace Placeholder Photos
All sections currently use stock photos from Pexels. To use your own:

**Wedding Week Events:**
- [ ] `src/components/WeddingWeek.astro` - 3 event photos (styles section at bottom)

**Montreal Sections:**
- [ ] `src/components/MontrealInfo.astro` - 3 Montreal photos (styles section at bottom)

**Lake Temagami:**
- [ ] `src/components/TemagamiInfo.astro` - 1 lake photo (styles section at bottom)

### 5. Review & Update Content
- [ ] Check all wedding dates and times in `src/wedding-data.ts`
- [ ] Verify venue information
- [ ] Update Montreal recommendations (add/remove items)
- [ ] Review Lake Temagami details

## 🚀 Testing
- [ ] Run `npm run dev` 
- [ ] Open http://localhost:4321
- [ ] Test on mobile view (responsive design)
- [ ] Check all navigation links
- [ ] Verify all content is correct

## 📦 Deployment
When ready to publish:
```bash
npm run build
```
This creates a production build in the `./dist/` folder.

## 🎨 Advanced Customization
Want to change colors, fonts, or layout? Check out:
- `src/styles/global.css` - Global styles
- `src/layouts/Layout.astro` - Color variables (lines 17-21)
- Individual component `.astro` files for layout adjustments

---

**Need help?** See `WEDDING_SETUP.md` for detailed instructions!

