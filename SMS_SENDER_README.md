# WristBud Emergency SMS Sender

This is a standalone Android mobile app that monitors the WristBud server for users with critical health status and automatically sends SMS messages to their emergency contacts.

## Features

- **Automatic Monitoring**: Continuously checks the server for users with critical health alerts
- **Emergency SMS**: Sends formatted SMS messages to emergency contacts
- **Location Integration**: Includes user location in emergency messages
- **Background Service**: Runs in the background even when app is closed
- **Auto-start**: Automatically starts monitoring service on device boot
- **SMS Tracking**: Prevents duplicate SMS for the same alert
- **Real-time Statistics**: Shows SMS sent count and last check time

## SMS Message Format

```
THIS IS MESSAGE IS FROM WRISTBUD: WE WOULD LIKE TO INFORM YOU THAT WE HAVE DETECTED A CRITICAL VITALS FOR [USER'S NAME]. LAST LOCATION SEEN IS [LOCATION]. HR: [HEART_RATE] BP: [BLOOD_PRESSURE] SpO2: [SPO2]% Temp: [TEMPERATURE]°F. Please check on them immediately.
```

## Setup Instructions

### 1. Server Setup

First, set up the Express server:

```bash
cd d:\WristBud
npm install
```

Create a `.env` file:
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=wristbud
PORT=3000
JWT_SECRET=your-secret-key
```

Set up the database:
```bash
mysql -u root -p < schema.sql
```

Start the server:
```bash
npm start
```

### 2. Android App Setup

1. Open the `sms-sender-app` folder in Android Studio
2. Build and install the app on your Android device
3. Grant the following permissions:
   - SMS permissions
   - Location permissions
   - Internet access

### 3. Configuration

1. Update the server URL in `APIClient.java`:
   ```java
   private static final String BASE_URL = "http://YOUR_SERVER_IP:3000";
   ```

2. For testing, update the test phone number in `MainActivity.java`:
   ```java
   String testPhoneNumber = "+1234567890"; // Your test number
   ```

## How It Works

1. **Monitoring Service**: The app runs a background service that checks the server every 30 seconds
2. **Critical User Detection**: Queries the `/api/critical-users` endpoint for users with critical alerts
3. **SMS Sending**: For each critical user, sends an SMS to their emergency contact
4. **Duplicate Prevention**: Tracks sent SMS in local database to prevent duplicates
5. **Location Integration**: Includes user's last known location in the message

## API Endpoints Used

- `GET /api/critical-users` - Get users with critical health status
- `POST /api/sms-status` - Report SMS sending status back to server

## Testing

### Test Critical Alert

To test the SMS functionality:

1. Insert a test critical alert in the database:
```sql
INSERT INTO alerts (user_id, alert_type, message, severity) VALUES 
(1, 'emergency', 'Test critical alert', 'critical');
```

2. Use the "Test SMS Functionality" button in the app

3. Or trigger a critical alert from the WristBud watch app

### Demo Mode

The server includes demo endpoints to generate test data:
- `POST /api/demo/critical` - Generate critical health values
- `POST /api/demo/abnormal` - Generate abnormal health values

## Permissions Required

- `SEND_SMS` - To send emergency SMS messages
- `ACCESS_FINE_LOCATION` - To get user location for emergency messages
- `ACCESS_COARSE_LOCATION` - Backup location method
- `INTERNET` - To communicate with the server
- `WAKE_LOCK` - To keep service running
- `RECEIVE_BOOT_COMPLETED` - To auto-start on device boot

## Important Notes

1. **Real Phone Numbers**: Make sure users have valid emergency phone numbers in the database
2. **SMS Costs**: Be aware that sending SMS messages may incur charges
3. **Location Privacy**: The app accesses location data for emergency purposes only
4. **Background Running**: The service is designed to run continuously for emergency monitoring
5. **Server Connection**: Ensure the server is accessible from the mobile device's network

## Troubleshooting

### SMS Not Sending
- Check SMS permissions are granted
- Verify phone numbers are in correct format
- Check device has cellular signal

### Server Connection Issues
- Verify server URL in APIClient.java
- Check server is running and accessible
- Ensure device has internet connection

### Service Not Running
- Check if service is enabled in app settings
- Verify auto-start permissions are granted
- Check battery optimization settings

## Database Schema

The app expects these tables in the database:
- `users` - User information including emergency contacts
- `alerts` - Health alerts and emergency notifications
- `health_data` - Latest health readings
- `sms_log` - Track sent SMS messages

## Security Considerations

- The `/api/critical-users` endpoint is intentionally unauthenticated for emergency access
- SMS messages contain sensitive health information
- Location data is included in emergency messages
- Consider implementing rate limiting to prevent SMS spam

## Future Enhancements

- Email notifications in addition to SMS
- Integration with emergency services
- Push notifications to family members
- Voice call capabilities for critical alerts
- Geofencing for location-based alerts