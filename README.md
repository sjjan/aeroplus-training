# AeroPlus Training

Web app (PWA) for flight training with AeroPlus, made for iPad and iPhone.

- **Instructor:** today's lessons, student progress, and a lesson sheet to grade every objective in the aircraft (Unsatisfactory / Needs improvement / Satisfactory / Excellent), with comments, lesson details (date, aircraft, route, wind, clouds, visibility, turbulence, hours) and sign-off.
- **Student:** progress towards the rating, next lesson, instructor feedback and results per lesson.
- **Admin:** syllabi (lessons and objectives), reports and CSV export.

The data model mirrors the AeroPlus Servoy tables `syllabus`, `syllabus_grades` and `contacts_syllabus`. This version runs on sample data (IR(A) and Night Rating syllabi) stored on the device.

Release: bump `APP_VERSION` in `index.html` **and** `CACHE_VERSION` in `sw.js`.
