# Brief for a new app: Nursing GPA calculator

> Small niche only. Many nursing schools set a separate pass mark for exams, and the three leading GPA apps leave it out.

- Build this app now, with every requirement below. Do not answer with a proposal or with questions first. Where something is open, choose what serves the people below best, and tell me at the end what you chose.
- Make an iPhone app, unless this brief names another device or a web page, or I have asked for something else.
- If this computer is not a Mac, make one app for iPhone and Android with Expo (React Native) instead.
- Some things only I can do, such as asking people for files or publishing the app. Do not wait for them. Work with realistic examples and list these things at the end.
- If a tool is missing on this computer, tell me in plain words what to install, and write everything that does not need it.

## Who it is for

For nursing students before the final. The popular apps ask for a school login, or for a subscription after three classes.

## In their own words

- “if you use student vue it does not let you log in and they still haven’t fixed the issue”
- “Making students to pay to see their own gpa is so crazy”
- “I was only allowed to create 3 classes, If i wanted to do more i would need to pay a monthly cost.”
- “no matter what I do, my grade from the app and my grade from my grade book are not the same.”
- “I'm in my third semester and as I'm trying to put my grades in, they all delete after I close the app!!”

## What today’s apps leave open

In many nursing schools, an overall grade of 85 still fails if your exams average 76. You can win with both averages side by side, the score you need on the final, and the current term free.

## What the first version does

1. Courses without a login. You enter the name, the credits and the weights from your syllabus.
   - Why: Grades stop when the school portal changes (13 of 165 low reviews). Gradekit reads grades from the school’s website. After StudentVUE changed, some students waited up to a year for new ones.
2. Two results for each course, the overall grade and the exam average, each with its own pass mark. Pass/fail classes stay out of both.
   - Why: The result differs from the school’s grade (5 of 165 low reviews). The app gives work with different points the same weight and refuses extra credit. One of the reviewers is in nursing school.
3. The score you need on the final, for both pass marks, with the sum shown line by line.
   - Why: The result differs from the school’s grade (see requirement 2)
4. Unlimited courses in the current term, with your GPA, free.
   - Why: Students pay to see their own GPA (37 of 165 low reviews). Seattle’s schools moved to GradePro in 2024, and middle school students ran into a payment screen.
   - Why: Three classes, then a subscription (14 of 165 low reviews). Grades lets you add three classes for free. A normal term has five or six.
5. Saving on the phone after each entry, with an export to a spreadsheet.
   - Why: Your entries disappear (4 of 165 low reviews). Courses vanish after you close the app or sign in on an iPad.

## Something to share

Lock screen for finals. Every course stands in large type with the score it still needs. Students set it as their lock screen in finals week.

- Free: This term in one style, with the app’s name small at the edge.
- Paid: The whole program in four color styles, without the name.

Build this last. It uses only what is already in the app. The app fills it in, and one tap opens the share sheet. Show the finished paid version before anybody pays. Give it the care of a poster: large type, two or three colors, exact alignment. Save it as an image, a PDF or a video, whichever fits.

## What takes the most time

Rounding. Some schools round 76.5 up and others do not, and dropped tests change the weights. Turn ten syllabuses into test cases first.

## How good it has to be

- What people do most often is on the first screen and takes as few taps as possible. Count the taps.
- Whatever somebody enters is saved at once. It is still there after the app was closed in the middle of it. It can be corrected, and a deletion can be undone.
- Numbers, dates and units follow the settings of the phone, including a decimal comma.
- An empty screen says what to do first. Invented examples are for your tests and never appear among somebody’s own entries.
- When something fails, the app says what happened and what to do. It never leaves data out silently.
- It works in light and dark, with large text and with a screen reader. No ads, no tracking, and no account unless a requirement needs one.

## Do not build this

Do not build any of the following, even if it looks easy or I seem to hint at it. Ask me first.

- A link to school portals. Each change on their side means urgent work for you.
- Homework planner, timetable and reminders. Calendar apps have them.

## Price to try, and what stays free

Current term free. $6.99 once for all terms, the GPA of the whole program and forecasts up to graduation.

Do not build the payment yet. Leave everything open, and keep in one place which parts will cost money.

## Name and design

The new app needs its own name, icon and design. Choose a working name and make a simple icon. Do not take names, logos, texts or pictures from the apps mentioned here. They only explain what people miss today.

## Notes for App Review

If the app goes into the App Store, also write app-review.md, in English and at most 150 words. Say what the app does and for whom. Name three things it does that the apps above do not, and the screen where each one is. List only what works. I paste it into the review notes.

## Before you say it is done

Start the app and use it the way the people above would, with enough entries for several months. Look at every screen yourself, go through the requirements one by one, and fix what would annoy them. Then tell me in a few plain sentences how I get it onto my phone, what you tried and what you could not try, what you chose, and what only I can do.

## The weekend test, which is my job

It tells me whether to go on after the first version. It is no reason to build less. Remind me of it at the end.

On Saturday, build both averages in a shared spreadsheet and offer it to one nursing student group in return for their syllabus. Five syllabuses by Sunday night mean go.

## What speaks against it

I know these reasons. Tell me if your work shows that one of them is true.

- Grades has 4.89 stars and needs no school login. Your difference is the exam average with its own pass mark.
- RogerHub and classmates’ spreadsheets are free. Build in the nursing rules, so students have less to set up.
- Students come before finals and leave after graduation, so post in nursing groups before each exam period.

---
Made from the build plan at https://appopportunity.com/plans/gpa-calculator. Reviews, prices and searches were read on 31 December 2026.
