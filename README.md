# 2027 Calendar Greetings

A single-page website where a visitor enters their name and downloads a personalised New Year 2027 greeting with a single-sheet calendar for the whole year.

**Live site:** https://taredevdatta.github.io/calendar-2027/

## मराठीत थोडक्यात

आपलं नाव लिहा, आवडता रंग निवडा आणि २०२७ चं एकपानी कॅलेंडर नववर्षाच्या शुभेच्छांसह JPG किंवा PDF मध्ये download करा.

## Features

- Personalised "Dear (name)," line on the downloaded file
- Five colour schemes: Blue, Green, Maroon, Purple and Orange
- Download as a square JPG (1754 × 1754) or a landscape A4 PDF
- Works on mobile and desktop
- The visitor's name is not sent or stored anywhere

## How to use the site

1. Enter your name.
2. Pick a colour.
3. Tap **Download JPG** or **Download PDF**.

## How to read the calendar

Find the column of the month and the row of the date. The day where they meet is the weekday.

Example: for **15 August 2027**, take the **AUG** column and the row containing **15**. It is a **Sunday**.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete website: layout, styles and script |
| `README.md` | This description |

There is no build step and no server. Fonts load from Google Fonts; the calendar and the files are generated in the browser.

## Customising

Edit `index.html`:

- **Greeting message:** the `MESSAGE` line
- **Colour schemes:** the `THEMES` list

## Credit

Devdatta Tare, Gadchiroli
