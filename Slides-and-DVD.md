# Slides and DVD

## PowerPoint presentations

Add one with **Add input**, **PowerPoint presentation…**, or drag the file onto the window. LiveCraft accepts `.pptx`, `.ppt`, `.pptm`, `.ppsx`, `.pps` and `.odp`.

LiveCraft does not play the presentation. It turns each slide into a picture, once, using **Microsoft PowerPoint** if it is installed, otherwise **LibreOffice**. It then shows the pictures like photos. Animations and transitions inside the presentation are not played. Neither program is shipped with LiveCraft.

- While it converts, the card says "Opening with ..." and "Converting slides n/total".
- **Previous slide** and **Next slide** buttons sit on the card, with a counter. They are also in the input's settings, and in the right-click menu under **Slide n**.
- `NextPicture`, `PreviousPicture` and `SelectIndex` do the same from [[remote control|Remote-control]]. A presentation stops at its first and last slide.
- **Change presentation…** swaps the file.

If neither program is found the input says "Neither PowerPoint nor LibreOffice is installed". If LibreOffice is installed without its Python, it says so.

The converted slides are kept in a `livecraft-slides` folder in your temporary folder, so reopening the same file is quick.

## DVDs

Add one from **Add input**, **DVD**:

- **Drive X:** for a disc in a drive,
- **VIDEO_TS folder…** for a copy of the disc on your disk,
- **ISO image…** for a disc image.

Dropping a DVD folder or an `.iso` on the window works too. A file that is not a DVD is refused with "No DVD here: pick a VIDEO_TS folder or an ISO image".

LiveCraft reads the disc's titles and chapters itself. In the settings, pick the **Title** (each is listed with its chapters and length), and use **Previous chapter**, **Next chapter** or the numbered chapters. The card has the same chapter buttons and a counter.

**Requirements and limits:**

- DVDs are played by FFmpeg's `dvdvideo` demuxer. It is in the gyan.dev "full" builds. Without it, a DVD does not open.
- Copy-protected discs only open if that FFmpeg can load libdvdcss.
- You pick the title and the chapter yourself in LiveCraft.
