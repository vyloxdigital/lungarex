Lungarex — lungarex.vercel.app
Images this folder must contain before the site goes live
=========================================================

The HTML references exactly twelve files by name. Drop your own files in
with these names and nothing else needs editing.

  lungarex-hero.webp                  hero, inside the aperture at the top
  lungarex-2-bottles-guarantee.webp   price card, 2 bottles        (#cost)
  lungarex-3-bottles-guarantee.webp   price card, 3 bottles        (#cost)
  lungarex-6-bottles-guarantee.webp   price card, 6 bottles        (#cost)
  lungarex-bonus-1.webp               The Ageless Brain & Body Protocol   (#extras)
  lungarex-bonus-2.webp               Forgotten Tonics From Your Kitchen  (#extras)
  lungarex-bonus-3.webp               Forgotten Remedies From Your Backyard (#extras)
  lungarex-guarantee.webp             money-back seal              (#promise)
  lungarex-review-1.webp              customer story 1             (#whatpeoplesay)
  lungarex-review-2.webp              customer story 2             (#whatpeoplesay)
  lungarex-review-3.webp              customer story 3             (#whatpeoplesay)
  favicon.png                         tab icon and manifest icon

Two names in the brief were corrected. "joilungarexntnexa-review-1.webp"
looked like a find-and-replace slip and is referenced here as
lungarex-review-1.webp. "lungarex-bonus-1.webp" was listed three times, so
the three guide slots use bonus-1, bonus-2 and bonus-3. Rename either back
if that was deliberate.

The hero also appears a second time further down, beside the instructions.
It is the same file, downloaded once.

The bottle photograph supplied with the brief is already in this folder as
lungarex-hero.webp, so the site renders as soon as it is deployed. Replace
it if you have a cleaner cut-out.


Shape and size
--------------

Any shape works, and the page handles the two situations differently.

Standalone images — the hero, the guarantee seal, the review screenshots
and the bottle beside the instructions — cap the WIDTH and let the height
run free. They keep their own proportions exactly. Nothing is cropped,
stretched, or boxed in with empty bands, so a tall screenshot renders tall
and a wide one renders wide.

  hero                 248 px wide at most
  guarantee seal       272 px
  review screenshots   336 px
  bottle by the steps  304 px

The price cards and the guide covers sit in rows of three, where one
unusually tall file would drag its neighbours' text down the card. Those
slots are a fixed-height box and the image is centred inside it at whatever
size fits:

  price cards          176 px wide, 176 px tall box
  guide covers         176 px wide, 192 px tall box

Supply everything at roughly twice those figures so it stays sharp on a
retina screen — around 700 px wide for the review shots and the hero, 400 px
for the cards. Larger than that is wasted bytes.

The width and height in each <img> tag hold the slot open while the file
downloads, which is what keeps the layout from jumping as the page loads.
They need not match your file exactly; if your shapes are very different,
update the two numbers in the tag and the page will reserve exactly the
right space.


Format
------

.webp keeps the page fast. To convert:

  cwebp -q 82 bottle.png -o lungarex-hero.webp

The favicon stays a .png. A transparent background suits the hero best,
since it sits on the pale blue glow of the aperture.
