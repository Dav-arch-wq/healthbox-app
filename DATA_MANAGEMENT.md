# Data Management Guide

## How HEALTHBOX Stores Your Data

HEALTHBOX uses your browser's **localStorage** to store all application data. This means your data stays on your device and never leaves your browser.

## localStorage Keys Used

The application stores data under these keys in your browser:

### Authentication
- **`current-user`** - Your current login session
- **`saved-accounts`** - All registered user accounts on this device

### Future Data Keys (when features are used)
- `healthbox_medications` - Your medication list
- `healthbox_medication_logs` - When you take your medications  
- `healthbox_health_metrics` - Blood pressure, heart rate, etc.
- `healthbox_profiles` - User profiles and settings
- `healthbox_care_circle` - Family members and caregivers

## Viewing Your Data

You can view your stored data using browser developer tools:

### Chrome / Edge
1. Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
2. Go to the **Application** tab
3. In the sidebar, expand **Local Storage**
4. Click on your site's URL
5. Look for keys like `current-user`, `saved-accounts`, etc.

### Firefox
1. Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
2. Go to the **Storage** tab
3. Expand **Local Storage**
4. Click on your site's URL
5. View the stored data

## Backing Up Your Data

Since localStorage is device-specific, you should back up your data manually:

### Manual Backup
1. Open browser developer tools (see above)
2. Copy the values of each localStorage key
3. Save them in a text file
4. Store securely

### Restoring from Backup
1. Open browser developer tools
2. Go to Console tab
3. Paste and run:
```javascript
localStorage.setItem('current-user', 'YOUR_BACKUP_DATA_HERE');
localStorage.setItem('saved-accounts', 'YOUR_BACKUP_DATA_HERE');
```

## Clearing Your Data

### Clear App Data Only
1. Open browser developer tools
2. Go to Application/Storage tab
3. Right-click on your site under Local Storage
4. Select "Clear"

### Clear All Browser Data
⚠️ This will delete EVERYTHING, not just HEALTHBOX data!

**Chrome/Edge:**
- Settings → Privacy and security → Clear browsing data
- Check "Cookies and other site data"

**Firefox:**
- Settings → Privacy & Security → Cookies and Site Data → Clear Data

## Data Privacy

### What Gets Stored
- Your email and password (in plain text - for demo purposes only!)
- User profile information
- Medication records
- Health metrics
- Care circle members

### What Does NOT Get Stored
- ✅ Your data never leaves your device
- ✅ No cloud backups
- ✅ No server synchronization
- ✅ No analytics or tracking

## Multi-Device Usage

⚠️ **Important**: localStorage data does NOT sync across devices.

- Each browser/device has its own separate data
- Logging in on a new device creates a NEW account
- You cannot access your data from another device

### Workaround
To use the same account on multiple devices:
1. Create the account with the same email/password on each device
2. Manually enter your medications and settings on each device
3. Keep devices updated manually

## Security Considerations

⚠️ **For Demonstration Only**

Current limitations:
- Passwords are stored in plain text
- Data is not encrypted
- No session expiration
- Anyone with device access can view data

**Do NOT use for:**
- Real medical data
- Production healthcare applications
- Storing sensitive personal information
- HIPAA-compliant environments

**For production use, implement:**
- Encrypted database storage
- Secure backend authentication
- Session management
- Access controls
- Audit logging

## Troubleshooting

### "Account already exists" error
- The email is already registered in localStorage
- Use a different email or log in instead
- To reset: Clear localStorage (see above)

### Lost my data after browser update
- Browser updates sometimes clear localStorage
- Always keep backups of important data
- Consider using browser sync if available

### Can't log in
- Clear localStorage and create a new account
- Check browser console for errors (F12 → Console)

### Data disappeared
Possible causes:
- Browser data was cleared
- Privacy mode / incognito (doesn't persist)
- Browser storage quota exceeded
- Different browser/device

## Best Practices

1. **Regular Backups**: Export your data periodically
2. **Single Device**: Use primarily on one device
3. **Browser Choice**: Stick with one browser
4. **Stay Logged In**: Don't clear browser data frequently
5. **Test Account**: Use demo credentials for testing

## Getting Help

If you encounter issues with data storage:
1. Check browser console for errors
2. Verify localStorage is enabled in your browser
3. Try a different browser
4. Clear data and start fresh
5. Review [FIREBASE_REMOVAL_SUMMARY.md](FIREBASE_REMOVAL_SUMMARY.md)

## Migration from Firebase

If you previously used the Firebase version:
- Old Firebase data is not accessible
- You need to create a new account
- No automated migration available
- Previous data cannot be recovered

See [LOCALSTORAGE_UPDATE.md](LOCALSTORAGE_UPDATE.md) for more details.
