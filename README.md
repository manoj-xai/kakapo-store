# Kākāpō Store

A colourful, maximalist website for fun desktop tools. On the shelf: **Tugg**, a rope launcher, and **Fishbowl**, a clipboard aquarium, both for Windows.

**Live site:** https://manoj-xai.github.io/kakapo-store/

## What is inside

- **Home page** with an about section, how it works, features and questions
- **Sign up and log in** powered by Supabase
- **Store page** that lists the tools
- **Tugg page** with a demo video, an interactive rope and install steps
- **Fishbowl page** with a demo video and install steps

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `signup.html` | Sign up and log in |
| `store.html` | The store |
| `tugg.html` | Tugg product page |
| `fishbowl.html` | Fishbowl product page |
| `fishbowl-demo.mp4` | Demo video shown on the Fishbowl page |
| `demo.mp4` | Demo video shown on the Tugg page |

## Built with

- HTML, CSS and JavaScript (no build step)
- [Supabase](https://supabase.com) for accounts
- GitHub Pages for hosting

## Run it on your computer

1. Clone the repository:

   ```bash
   git clone https://github.com/manoj-xai/kakapo-store.git
   ```

2. Open `index.html` in your browser.

## Connect your own Supabase project

1. Create a project at [supabase.com](https://supabase.com).
2. In `signup.html`, set these two values:

   ```js
   const SUPABASE_URL = 'https://YOUR-PROJECT.supabase.co';
   const SUPABASE_KEY = 'YOUR_PUBLISHABLE_KEY';
   ```

3. In Supabase, open **Authentication → URL Configuration** and add your website address as the **Site URL** and a **Redirect URL**.

Use only the **publishable** key in the website. Never put the secret key in these files.

## About Tugg

Tugg is a small Windows app. Press a shortcut, pull the rope, and your chosen website, app or file opens. Download it from the [latest release](https://github.com/manoj-xai/tugg/releases/latest).

## About Fishbowl

Fishbowl is a desktop fish tank for Windows. Copied text swims as a sea animal, and secrets are swallowed by a pelican eel. Download it from the [latest release](https://github.com/manoj-xai/Fishbowl/releases/latest).

## Author

Made by [Manojkumar R](https://github.com/manoj-xai).