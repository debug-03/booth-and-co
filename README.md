# Booth & Co.

*A moment. A little forever.*

**Live Website:** https://booth-and-co.vercel.app/

Booth & Co. is a little project I built because I wanted to bring the experience of an actual photo booth to a website.

The idea is simple: you step into the booth, choose how many pictures you want to take, get ready for the countdown and capture your moments. You can use it on your own, with friends or with your partner.

Once you're done, you can go through your pictures, retake any photo you don't like, try different filters and customise how your final photo strip looks. You can also turn up to four pictures into a small animated GIF.

I wanted the website to have that old photo booth feeling, so I went with a retro-inspired look rather than making it feel like a regular camera app.

### What you can do

- Take 3, 4, 5, 6 or 8 pictures in one session.
- Choose between Classic, Pastel and Retro themes.
- Use your camera with a countdown before each picture.
- Turn mirror mode on or off.
- Get pose suggestions for solo pictures, friends or couples.
- Preview your pictures and retake individual shots.
- Apply filters like Vintage, Black & White, Noir and Natural.
- Change photo strip borders and layouts.
- Create an animated GIF using up to four pictures.
- Download your photo strip as a PNG or print it.

### How it was built

The project uses **HTML, CSS and JavaScript**.

I kept everything in one file instead of creating separate HTML, CSS and JavaScript files.

- **HTML** – Provides the basic structure and elements of the photo booth.
- **CSS** – Handles the complete visual design, including the layout, typography, colours, animations and retro styling. The CSS is written inside the `<style>` tag in the HTML file.
- **JavaScript** – Handles the working part of the website, including camera access, countdowns, capturing photos, filters, retakes, GIF creation and other interactions. The JavaScript is written inside the `<script>` tag in the HTML file.

Since the CSS and JavaScript are embedded in `index.html`, GitHub identifies the main file as HTML. They are still being used; they just aren't stored in separate files.

### Run it locally

1. Clone this repository:
   ```bash
   git clone https://github.com/debug-03/booth-and-co.git
   ```
2. Open the project folder.
3. Open `index.html` in your browser.
4. Allow camera access when prompted.

Camera access requires HTTPS or localhost.

---

Built as a small project, with a lot of attention to the little details.
