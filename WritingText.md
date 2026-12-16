Hi Geoff,

Thank you so much – I'm really glad the record retention enhancement worked well for you!

Thanks also for spotting the Sample Year default. I checked it: it wasn't fixed to 2026 – it followed the current year, so it would have changed to 2027 on January 1. Even then, it would still have hidden open samples from other years (for example, a 2027 sample created in 2026).

I've fixed it, and the change is now deployed to QA:
- The Sample Year filter now defaults to blank, so clicking Search shows all open samples from every year without clearing the field first.
- Entering a year (e.g. 2026 or 2027) still filters by that year.
- Clear resets it to blank, and it stays blank after a page refresh.
- Closed = No remains the default.

No need to log an issue for this. Please give it a quick try in QA when you have a moment, and let me know if you'd like any adjustments.

Thanks,
Manikant
