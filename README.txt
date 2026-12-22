HER LITTLE UNIVERSE — BLACK ROMANTIC EDITION

Files:
- index.html
- assets/share-preview.png

To personalize:
1. Put your photos in assets/ as memory-1.jpg through memory-6.jpg.
2. Put your chosen music file at assets/our-song.mp3.
3. Open index.html and edit the SETTINGS object near the bottom:
   - loveLetter
   - signature
   - memories (captions and image names)
   - reasons
   - quiz
   - flowers

Social sharing preview:
- assets/share-preview.png is a 1200x630 Open Graph preview image.
- In index.html, replace https://YOUR-DOMAIN.com/assets/share-preview.png
  in BOTH og:image and twitter:image with the actual public HTTPS image URL
  after you deploy the site.
- Social platforms usually need the page and image to be publicly reachable.
  Some platforms cache previews, so refresh their link preview after changes.

Music:
- Browsers often block autoplay with sound until the visitor interacts.
  The page attempts autoplay and keeps a visible play/pause control as fallback.

No reduced-motion CSS or setting is included. Animations are enabled.
