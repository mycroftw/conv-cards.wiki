# Michael F's convention cards in LaTeX using GRBCCE (Gordon Bower's Convention Card Editor)
LaTeX, like many other tools originally devised in academia on the UNIX platform, is amazing if you know how to use it, and utterly incomprehensible if you don't.

The ACBL convention card is a complicated page, with lots of checkboxes and explanation lines in odd places.

Many computer editors have been made for people to fill out this card, all with problems.  Anything involving MS Word will utterly b0rk the formatting if you put in one space too many, for instance (and who knows what Star/Open/LibreOffice will do to it).  Most other editors have been abandoned for over a decade.

So, is the best solution combining ACBL with LaTeX?  Maybe.  And that's what GRB did.

Michael knows LaTeX well (if not well enough to actually do image creation like this), and is happy in a non-WYSIWYG editing environment.  So for Michael - this works.  It takes about 10 minutes to build a card from a written sample, and it takes longer to do the git dance than it does to fix and reprint them on changes - even complete changes like switching to Power doubles/1NT for takeout from standard.

Convention cards change over time as partners refine their agreements.  Keeping track of what is current and when things were changed is a problem.  SCRs like Github are designed explicitly for that.  Determining what the difference is is a nightmare for diagrams, but since the actual source generating the images is .tex files - perfect.  Hosting the pdfs in Github as well is non-standard, but provides a universal place online to point opponents (or potential partners) to.

## Legal nonsense

The original, 2000-era card style file and templates are copyright Gordon R. Bower as mentioned in the files.  The 2022-era rewrite uses the basic functions (for card circling, checkboxes, etc.) - used by permission, but is a complete rewrite, and is copyright 2022 Michael Farebrother.  All real cards are mine.

- Everything in the orig folder should be (apart from whitespace) exactly like they are at [Gordon's site.](https://taigabridge.net/latex/grbcce.htm)  
- Everything in the template folder are the changes that I use (mostly spelling and formatting fixes, but automatic red diamonds and hearts.  Oh, and I put a baseline in that provides the date of the card and "made with GRBCCE and LaTeX" advertising).
- Everything in the main folder should be sources and pdfs of my various partnerships.
- gbrccemf.sty in the main folder tweaks the card itself for South African Texas transfers (Alertable 4C -> hearts, 4D -> spades instead of Announceable 4D -> hearts, 4H -> spades).  Since one of my main partnerships uses SATexas, it's worth fixing it just for me.
- grbcce2022 and the latex_cc_template2022.tex are the new era card (still imperfect as of April 2022).

The contents of the `template` folder (style files, templates and examples) are available for use, and modification for any purpose you choose, provided modifications are clearly marked.

Use of the PDF files for any bridge-related purpose (especially by my opponents) is granted.

Use of the tex files as examples for your own cards is fine, provided my and my partners' names are removed.  You are not allowed to misrepresent what my and my partners play for any purpose whatever.

I would be very happy to build one of these for you; less happy to maintain it through 14 changes a year, every year.  Talk to me.

## How to use

1. clone the repo, or just the template files (the sty, the template and the example).
1. copy the template to your working .tex file.
1. read the header on the template **carefully**.  It will break if you do it wrong.  Key reminders:
  - do not delete/comment out `\newcommand`s.  You can leave them empty.
  - do comment out (you can delete, but if you want to check them later...) unchecked checkboxes.
  - suits are `\c, \d, \h, \s`.  You may need to escape the next character, for instance: `(through 2 \c\)`.
  - you can use `\rd` and `\rh` for red diamond and red heart, and `\bc` and `\bs` for black club and spade.
  - Override standard formatting of text with:
    1. `\redreg{}` and `\redbold{}` for alertable/ **bold alertable** text
    1. `\bluereg{}` and `\bluebold{}` for announceable/ **bold announceable** text
    1. `\regtext{}` and `\boldtext{}` for non-alertable/ **bold non-alertable** text (in places where the default is alertable).  `\regbold{}` is an alias for `\boldtext{}` because I always forget.
  - for card selection in the lead sections, put the *number* of the card led if not default. For example, `\newcommand{\KJTx}{3}` means you lead the T from KJTx.  Multiple selections are supported, see the header.
  - If text lines look too high or too low, two commands can help:
    1. `\pfix` should be appended to any line of text with descenders: 'g', 'j', 'p', 'q', 'y'.
    1. `\xfix` should be appended to any line of text that is pure lowercase, with neither ascenders ('b', 'd', 'l', ...) nor numbers.  Note: text that is just suit symbols, or `\rh + \s`, need `\xfix`.
  - `\hspace{}` can be used to pull or push text to fit the line underneath.
4. Fill in the information in each textbox just as you would on the card.  The comments on what means what are relatively straightforward, but it's still helpful to have a card handy to follow along.
1. Uncomment the checkboxes you want to have checked.  Again, the comments are helpful, and the checkboxes are in order L->R as well as abbreviated sanely.  Still handy to have a real card.
1. Do all the LaTeX things - linting, inspection, make, preview...As will not surprise you at all, getting it to compile the first time can be a hassle; once it does, getting it right is almost mindless.

## Enjoy!

I realize that LaTeX is a bit of a jump to get on, especially if you haven't done any programming.  But this really is 90% "fill in the blanks" and "remove `%` comment symbols", and learning how to make the silly thing.  It really is almost faster for me to make a card in the template than it is to fill it out by hand.  I would like to encourage anyone who thinks they can learn this thing to try it at least once.