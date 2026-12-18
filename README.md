Build my GitHub profile README as a stack of animated SVG cards. Everything is made of squares, like the GitHub contribution graph. Use Node.js (ES modules), no framework.

ABOUT ME
GitHub username: OmarShawkey13
Name for the header: OMAR
Role: Mobile Application Developer · Flutter & Android
Location: Cairo, Egypt
Tagline for the footer: Be the best version of yourself.

About, newest first, as commit messages:
- Building RCKeyboard, a custom Android IME with Kotlin & Java (now)
- Maintaining context_menu_android Flutter package & testing/performance optimization (2026)
- Shipping production Flutter apps with Clean Architecture & Bloc/Cubit (2025)
- Studying Business Information Systems at Al-Alsun Higher Institute (2023-present)
- Started Freelance Flutter Development (private & public repos) (2024)

Stack (16 tools, 8 per row):
Flutter, Dart, Kotlin, Java, Android, Firebase, SQLite, Cloudinary, OneSignal, Postman, Git, GitHub, Android Studio, VS Code, Figma, Bloc

Projects (6 repos/products, rendered as 3 rows of 2 half-width cards):
1. RCKeyboard | https://rckeyboard.online/ | Highly customizable native Android IME focused on an iOS-inspired experience, multilingual layouts, suggestions, and smooth performance. | Kotlin | Kotlin, Java, Android
2. context_menu_android | https://pub.dev/packages/context_menu_android | Flutter package for implementing Android-friendly contextual menu interactions with a clean, reusable API. | Dart | Flutter, Dart, Package
3. Piko — Real-Time Chat | https://github.com/OmarShawkey13?tab=repositories | Real-time Flutter messaging app with instant sync, user presence, typing indicators, and media handling. | Dart | Flutter, Firebase, Bloc
4. Ripple — Social Media | https://github.com/OmarShawkey13?tab=repositories | Social media app featuring posts, comments, likes, following, notifications, and predictable state management. | Dart | Flutter, Firebase, Bloc
5. Checkmate Elite — Chess | https://github.com/OmarShawkey13?tab=repositories | Complete Flutter chess app featuring structured state management, smooth animations, and optimized rendering. | Dart | Flutter, Bloc, Clean Arch
6. Wallix — Wallpapers | https://github.com/OmarShawkey13?tab=repositories | Wallpaper app with categorized content, pagination, caching, image manipulation, and robust API error handling. | Dart | Flutter, Dio, SQLite

Links (4 buttons, 23% width each):
- GitHub: https://github.com/OmarShawkey13
- LinkedIn: https://www.linkedin.com/in/omarshawkey/
- Stack Overflow: https://stackoverflow.com/users/7804702/omar-mohamed
- Email: mailto:omar.mohamed.flutter@gmail.com

FILES
- profile/config.json: every detail above. It's the only file I edit later.
- profile/fetch.mjs: reads my public data from the GitHub GraphQL API using GITHUB_TOKEN: the contribution calendar, commits, pull requests, issues, stars, repos, followers and language sizes. Save it to profile/data/github.json. With no token, print a message and exit without an error.
- profile/render.mjs: draws every card twice (light and dark) into profile/cards/, and writes README.md.
- .github/workflows/profile-cards.yml: runs every day, by hand, and when I push changes to profile/ (but not profile/cards/). It installs, fetches, renders, and commits only if something changed. Give it "contents: write" permission and use the built-in GITHUB_TOKEN.
- .gitignore: node_modules and profile/data.
Use sharp to read the photo, simple-icons for the logos and subset-font for the font. Pin the exact versions and commit package-lock.json. If simple-icons doesn't have a logo (for example Bloc, Java/OpenJDK, or VS Code), draw a clean simple line icon fallback.

GITHUB'S RULES
- Cards are loaded as images, so: no JavaScript, no hover, no outside files. Animate only with CSS keyframes inside each SVG.
- Put JetBrains Mono inside each SVG as base64, cut down to only the letters that card uses.
- An SVG can't have clickable parts, so each project and each link is its own card wrapped in a link.
- In README.md use <picture> with prefers-color-scheme to switch light and dark. Full-width cards are width 100%, stats/languages and projects sit in pairs at 49%, the link buttons at 23%. Give every image alt text.

ANIMATION
- A card can't know when someone scrolls to it, so every card loops: build, hold, clear, build again, every 10 to 14 seconds. It should be finished and readable for most of that time.
- Squares pop in one after another with small delays, so the build ripples across the card.
- The resting state is always the finished card. With prefers-reduced-motion, show the finished card and no movement.

THE CARDS (full width is 1280 wide, half width is 630)
1. Header, 1280x420. Left: my photo (profile/avatar.jpg) cropped tightly to my face and redrawn as a 40x40 grid of small rounded squares in 7 shades of the accent, with the plain background as empty squares. Flip the shades between light and dark mode so it always reads as a face. Right: "OMAR" in a 5x7 pixel font on a grid of squares. The grid starts as a random contribution graph, then the name's squares light up from left to right and a soft light sweeps across them. Role and location underneath.
2. About: a git log --graph panel. Each line has a short hash made from its text, the message and the date. The newest one says (HEAD -> main). The branch line draws down as the commits appear. Include a subtle comment line at the bottom noting that some production and freelance repos are private.
3. Stack: 8 square tiles per row (2 rows total), with the logo and the name, flipping in one by one.
4. Stats, half width: commits, PRs, issues, stars and repos as towers of stacked blocks that drop in, with the number on top. Use a log scale so small numbers still show.
5. Languages, half width: a 10x10 grid where each square is 1%, filling in square by square, with a legend.
6. Streak: the full year graph. Then the squares of my longest streak light up one day at a time. Beside it: total contributions, current streak and longest streak, with dates.
7. Projects: a small heading card, then 6 half-width cards (3 rows of 2) with the project name, one-sentence description, language dot and tags.
8. Links: four small buttons with logos (GitHub, LinkedIn, Stack Overflow, Email).
9. Footer: "git push origin main", a bar of squares filling up, then "Everything up-to-date", with the tagline underneath in subtle secondary text.

REAL NUMBERS
Never invent numbers. If there is no fetched data, use sample data and put a small "Sample data" label on the cards that use it.

COLOURS (light / dark)
- Card #FBF3EC / #140A0B, border #EAD3CC / #2E1A1C, text #1E0B0C / #FBF3EC, secondary text #7A5E5A / #A98F8B
- Squares from empty to full: #F1E2DD #F7C6BF #F08A80 #E1141A #9A0B10 / #24100F #5A0D12 #9A1218 #E1141A #FF5A5E

CHECK IT
Render the cards, check that every SVG is valid, and make a simple local preview page that shows them in light and dark at GitHub's README width. Run it and give me the link. Don't push anything: I'll do that.
