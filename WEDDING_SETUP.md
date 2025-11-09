# Wedding Website Setup Instructions

## 🎉 Your Wedding Website is Ready!

I've transformed the Astro blog template into a beautiful wedding website with all the information you provided.

## 📸 Adding Your Wedding Photo

**IMPORTANT:** Replace the placeholder wedding photo with your actual cliff photo:

1. Save your cliff photo as `hero-photo.jpg`
2. Place it in the `/public/` folder (replace the existing placeholder)
3. The photo will automatically appear in the Hero section

## ✏️ Customizing Your Content

### Update Partner Name
Search for `[Name]` or `[Partner Name]` in these files and replace with the actual name:
- `src/wedding-data.ts` - Line 3
- `src/components/Header.astro` - Line 31
- `src/components/Footer.astro` - Line 14
- `src/layouts/Layout.astro` - Line 8

### Edit Wedding Details
All wedding information is centralized in `src/wedding-data.ts`:
- Basic ceremony details
- Wedding week events
- Montreal recommendations
- Lake Temagami information

### Adding Real Photos
The website uses placeholder photos from Pexels. To use your own:
1. Add photos to `/public/` folder
2. Update the image URLs in the component style sections:
   - `src/components/WeddingWeek.astro` - Events photos
   - `src/components/MontrealInfo.astro` - Montreal photos
   - `src/components/TemagamiInfo.astro` - Lake photo

## 🎨 Design Features

✅ Hero section with wedding details and photo frame
✅ Divider box at bottom of hero with "Save the Date"
✅ Alternating left/right layouts (desktop)
✅ Mobile-friendly with photo after content
✅ Reused existing SVG decorations (stars, icons)
✅ Consistent border styling from original template

## 🚀 Running the Website

```bash
npm install
npm run dev
```

Then visit: http://localhost:4321

## 📱 Sections

1. **Hero** - Wedding date, time, venue, and your photo
2. **Wedding Week** - All three events (Stag/Hen, Pre-wedding, Wedding Day)
3. **Montreal Info** - Introduction, restaurants, desserts, activities
4. **Lake Temagami** - Post-wedding adventure details
5. **Footer** - Wedding summary and date reminder

## 🎯 Navigation

The header navigation now links to:
- Wedding Week
- Montreal
- Lake Temagami

All sections are anchor-linked for smooth scrolling!

## 💝 Have fun planning your special day!

