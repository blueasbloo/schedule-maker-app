# Stream Schedule Maker

Create a weekly stream schedule image with your own theme, timezones, social handles and artwork, then export it as PNG or JPEG. Built with React, TypeScript, Vite and Material UI, and also available as an Electron desktop app.

## Development

```bash
npm install
npm run dev            # web app (Vite)
npm run electron:dev   # desktop app
npm run build          # type-check and production build
npm run electron:build # package the desktop app
npm run lint
```

## How to Use

### Getting Started

- Choose a color theme and toggle light/dark mode.
- Select the starting day of the week.
- Choose your timezone(s) and enter your social media handle(s).
- Choose a schedule layout, upload a background image, and add activities.

### Creating Your Schedule

- Click a day to customize it, then use **Add Entry** to add an activity.
- Choose **Stream** or **Offline** as the activity type. Offline entries show your custom text, or "OFFLINE" by default.
- Set the time (24-hour format, or switch off **Show time** to hide it), title, subtitle, member-only status, and tags.

### Timezone Configuration

- Open **Timezone Settings** and enable up to 3 timezones.
- Times are converted automatically in the Preview, and time tags indicate when an activity falls on the next day in a given timezone.

### Social Media Handles

- Open **Social Media** and add up to 5 handles (YouTube, Twitch, Twitter, TikTok, Discord).
- Toggle **Show Artist** to display the artist's name/handle in the Preview.
- Handles appear as chips with platform icons at the bottom of the image section.

### Layout Configuration

- Open **Layout Settings** to set the title shown above the schedule.
- Toggle **Transparent Background** to use your uploaded image as the full background.
- Choose **Left Side** (content left, image right) or **Right Side** (content right, image left) to fit your image composition.

### Customizing Your Image

- Click **Upload Image**, then open the Preview tab and click the Settings icon above the image.
- Drag to reposition; use sliders for scale and rotation; use buttons for 90° rotations and horizontal/vertical flips; use position inputs for precise adjustments.
- Click **Reset All** to revert all changes.

### Exporting Your Schedule

- Click **Export Schedule** in the Preview and choose PNG or JPEG.
- Exports are 16:9, in Standard (1600x900) or High (1920x1080) quality.
