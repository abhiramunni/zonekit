# ZoneKit — Time Zones Without the Headache

It is 7 PM for you in India. What time is it for your sister in Toronto,
your teammate in London, your friend in Dubai? ZoneKit lays every city
you care about on one 24-hour ribbon so you can see who is at work, who
is at dinner and who is fast asleep — before you call, book or message.
No signup, no backend: everything lives in your browser's localStorage.

**Live:** https://abhiramunni.github.io/zonekit/

## What it does

- **The 24-hour ribbon board** — up to eight cities (from a list of 15:
  Bengaluru, Kochi, Dubai, Doha, London, Berlin, Toronto, New York,
  Chicago, San Francisco, Singapore, Tokyo, Sydney, Auckland and
  Kathmandu), each drawn as a full Indian day, midnight to midnight IST.
  Gold is their working day, deep brown is their night. Drag the hour
  scrubber and every ribbon, local time, date and status updates live.
  Times come from your browser's built-in time-zone rules, so daylight
  saving is always handled — London really is 5.5 hours behind India in
  winter and 4.5 in summer.
- **Overlap finder** — pick two to four cities and a mode (working hours
  9 AM–6 PM, or awake hours 8 AM–10 PM). ZoneKit scans the chosen day in
  15-minute steps and reports every window when everyone is inside those
  hours, written in IST first and then in each city. When there is no
  honest overlap, it says so plainly instead of fudging one.
- **Call windows** — pick where family lives and get their polite hours
  (8 AM–10 PM their time) and their working day translated onto your
  Indian clock, with a warning when the window crosses your midnight.
  Includes a six-item kindness checklist with saved ticks.
- **Flight arrival** — enter take-off day and time from India, journey
  length and destination. ZoneKit computes the local landing time and
  day, the time difference, and one honest jet-lag tip based on when
  you actually land.
- **Plain-language guides** — why India is half an hour off, what
  daylight saving really does, Kathmandu's 45 minutes, the date line,
  writing times with their zone, and reading 24-hour ticket times.
- **Saved plans** — save an overlap window or a flight arrival, copy the
  lot into a family group chat, delete individually, or erase everything
  with a two-tap guard.
- Cinematic intro (tap to skip, quick on return visits), a three-step
  welcome tour, copy-this-moment for the scrubbed hour, and a live India
  clock in the hero.

## Hand-checked examples (13 December, winter rules)

- 7:00 PM IST = 1:30 PM London, 8:30 AM Toronto, 5:30 PM Dubai,
  9:30 PM Singapore, 12:30 AM next day in Sydney.
- Bengaluru + London + Toronto share **no** working-hours overlap in
  December, but share awake hours **6:30 PM – 10:00 PM IST**
  (Toronto 8:00 AM – 11:30 AM, London 1:00 PM – 4:30 PM).
- Toronto polite hours (8 AM–10 PM there) are **6:30 PM – 8:30 AM IST**.
- Take off 2:30 AM IST, fly 4h 30m to Dubai, land **5:30 AM** local.

## Tech

One self-contained `index.html` (plus two AI-generated photos), vanilla
JavaScript, `Intl.DateTimeFormat` for all time-zone maths — no API keys,
no network calls for data, no tracking. Warm editorial design: ivory
paper, espresso ink, bronze and terracotta, Fraunces + Inter, slow
Ken Burns photography, and a ribbon-board layout built for scrubbing.

## Privacy

Your cities, checklist ticks and saved plans are stored only in your
browser's localStorage under `zonekit_v1`. Erase everything from the
Saved Plans section at any time.
