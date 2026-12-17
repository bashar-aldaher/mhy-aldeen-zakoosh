Mhyaldeen Zakoosh — Portfolio website
======================================

Files
-----
index.html     The whole website (HTML, CSS and JavaScript in one file)
avatar.jpg     Small round photo in the top bar
portrait.jpg   Large photo in the top (hero) panel and in the "Who am I?" section
works/         All design images shown in the gallery

Open it
-------
Double-click index.html to open it in a browser. No install or build step.

Add a new design to the gallery
-------------------------------
1. Put the image in the works/ folder (JPG or PNG).
2. In index.html, find "const works=[" and add a line like:
   {t:{en:"Project name — Short description"},cat:"brand",img:"works/file-name.jpg"},
   cat can be: "brand" (Graphic design), "social" (Social media) or "print" (Print).
   The "Print" filter appears automatically once at least one item uses cat:"print".

Main colors (at the top of index.html, in :root)
------------------------------------------------
Light mode                          Dark mode
Background  #f5f2ec  --paper        #151412
Surfaces    #fffdf9  --card         #1d1b18
Text        #161412  --ink          #ebe6dc
Accent      #f4511e  --acc          #f26a40
Light values are under ":root", dark values under ":root[data-theme=dark]".
Change --acc (and --acc-block for the contact section) to recolor the accent.
The three service cards have their own colors in the lines with --c1 / --c2 / --c3.

Contact links are in the "contact" section near the bottom of index.html.

Publish online
--------------
Drag the whole folder onto https://app.netlify.com/drop to get a free link,
then connect a custom domain from the Netlify site settings if wanted.
