# TwDM - Twitter DM Bot & Bulk Message Sender

A Chrome extension for automating Twitter/X Direct Messages. Send mass DMs to followers and users efficiently.

## Features

- Bulk DM sending to multiple users
- Automated message personalization with template variables
- Bot management system
- Unlimited messaging (Pro features unlocked)
- Twitter/X API integration

## Installation

### Manual Installation (Developer Mode)

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer mode** (toggle in top right)
3. Click **Load unpacked**
4. Select the `3.1.0_0` folder
5. The extension should now appear in your extensions list

## Usage

1. **Login to Twitter/X:**
   - Open `https://x.com` or `https://twitter.com` in Chrome
   - Make sure you're logged into your account

2. **Connect Extension:**
   - Click the extension icon in Chrome toolbar
   - Click "Login" to authenticate with your Twitter account

3. **Create a Bot:**
   - Go to "Bots" section
   - Create a new bot with a message template
   - Use variables like `<USERNAME>`, `<FULLNAME>`, `<FIRSTNAME>`, `<LASTNAME>`

4. **Send Messages:**
   - Go to "Send" tab
   - Enter usernames (one per line, comma-separated, or from a file)
   - Click "Send" to start the automation

## Template Variables

- `<USERNAME>` - Twitter username
- `<FULLNAME>` - Full display name
- `<FIRSTNAME>` - First name (if available)
- `<LASTNAME>` - Last name (if available)

## Technical Details

- **Manifest Version:** 3
- **Extension ID:** ogopfieopmjnjjbjcchehndigkkknf (if installed from Chrome Web Store)
- **Version:** 3.1.0

## Modifications

This version includes:
- Paywall bypass (unlimited messaging)
- Fixed CSRF token validation
- Suppressed solver errors
- Suppressed aria-hidden warnings
- Removed differential_fingerprint from manifest

## Permissions

- `cookies` - Access Twitter/X authentication cookies
- `storage` - Store bot configurations and settings
- `tabs` - Detect active Twitter/X tabs
- `unlimitedStorage` - Store large user lists

## Disclaimer

This extension is for educational purposes. Use responsibly and in compliance with Twitter/X Terms of Service. Automated messaging may violate platform policies - use at your own risk.

## License

See original extension terms from ExtensionsFox.

