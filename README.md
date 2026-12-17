# Caffeine Wrapped

Track the energy drinks and caffeinated drinks you have, and get a Spotify Wrapped–style recap for any month or year.

It's a single self-contained web page: `index.html`. No build step and no dependencies apart from Google Fonts.

## Features

- **Quick add.** One tap logs common drinks, including Red Bull, Monster, Celsius, Bang, Ghost, Reign, Rockstar, C4, Alani Nu, Bum, coffee, cold brew, espresso, tea, Diet Coke and Coke Zero.
- **Flavor picker** for every drink. You can save your own flavors, and add your own drinks to Quick add.
- **Today's can or cup.** The gauge fills toward 400 mg, the FDA's suggested daily maximum for healthy adults. Switch the picture between an energy can and a coffee cup.
- **Calendar.** Each day is coloured by how much caffeine you had. Tap a day to see its stats.
- **Log for any past day,** and edit or delete drinks.
- **Wrapped.** A swipeable recap for any month or year:
  - total drinks and caffeine
  - your top drink, top 5 and top flavor
  - your caffeine personality
  - your most wired day and longest streak
  - money spent
  - a comparison with the previous period
- **Share card.** A Strava-style image of your stats: Orange, Night or see-through sticker, in Story or Post size.
- **Friend groups and leaderboards.** Make a group, share your stats code in the group chat, and paste your friends' codes to rank everyone by caffeine, drinks, money spent, streak, most wired day or drinking days, for the month or the year. A code holds only your nickname, totals and top drink, never your individual drinks. Nothing is uploaded: codes travel through your chat.
- Light and Dark mode.
- Back up and import your log as text.

## Running it

Open `index.html` in a browser, or host it anywhere that serves static files, such as GitHub Pages.

## Where your data is saved

- **Running as a Claude artifact:** each person's log is saved privately to their own Claude account when they have permission to save there. Otherwise it is saved in their browser.
- **Anywhere else:** the log is saved in the browser's local storage on that device. Use "Back up or move your log" to keep a copy.
- **Save image** on the share card only works as a Claude artifact. Elsewhere, use **Copy image**.

The caffeine amounts are typical label values. Check your own can or cup.
