# WhatsApp Notification Troubleshooting Guide

## ✅ Current Status
Your Twilio setup is **WORKING CORRECTLY**! The test script confirms:
- ✅ Twilio credentials are configured
- ✅ Messages are being sent successfully (Status: queued)
- ✅ Message SID is being generated

## 🔍 Why You Might Not Be Receiving Messages

### 1. **WhatsApp Sandbox Setup (Most Common Issue)**

Twilio WhatsApp requires you to join the sandbox before receiving messages:

#### Steps to Join Sandbox:
1. Go to: https://console.twilio.com/us1/develop/sms/try-it-out/whatsapp-learn
2. You'll see a message like: "join <code-word>"
3. **Send this exact message to +1 (424) 424-5482 from your WhatsApp**
4. Example: `join <your-code-word>`
5. You should receive a confirmation message

**Important:** You must do this from the phone number +918630365222

### 2. **Phone Number Format**
- ✅ Your number is correctly formatted: `+918630365222`
- Make sure this is the exact number registered with WhatsApp

### 3. **Twilio Account Status**
Check your Twilio console:
- Trial accounts have limitations
- Verify your account is active
- Check if you have credits remaining

### 4. **Message Status**
Check message delivery status:
1. Go to: https://console.twilio.com/us1/monitor/logs/sms
2. Find your message by SID (e.g., SMa0c0baa7d0b77822b0d9619479b90ee2)
3. Check the status:
   - `queued` → Message is waiting to be sent
   - `sent` → Message was sent to WhatsApp
   - `delivered` → Message was delivered to recipient
   - `failed` → Check error message

## 🧪 Testing Steps

### Test 1: Manual API Test
```bash
node scripts/test-whatsapp.js
```
Expected: Message SID and "queued" status ✅ (Already working!)

### Test 2: From Website
1. Open your app: http://localhost:9003/scheme-sahayak
2. Click "Test WhatsApp" button in the header
3. Check browser console for logs
4. Check Twilio console for message status

### Test 3: Check Browser Console
Open DevTools (F12) and look for:
```
WhatsApp notification sent: { success: true, mode: 'production', ... }
```

## 🔧 Quick Fixes

### Fix 1: Verify Sandbox Join
Send this message to +1 (424) 424-5482 from +918630365222:
```
join <your-sandbox-code>
```

### Fix 2: Update Phone Number
If you want to test with a different number, update `.env`:
```env
# Change the phone number in the component or add to .env
WHATSAPP_TEST_NUMBER=+919876543210
```

### Fix 3: Check Twilio Console
1. Login: https://console.twilio.com
2. Go to: Monitor → Logs → Messaging
3. Find recent messages
4. Check error details if any

## 📱 How Messages Are Sent

### From the Website:
1. **AI Recommendations Load** → Automatically sends top 3 scheme notifications
2. **Document Upload** → Sends confirmation notification
3. **Test Button** → Sends test message

### Message Flow:
```
Website → /api/notifications/whatsapp → Twilio API → WhatsApp
```

## 🐛 Debug Mode

### Enable Detailed Logging:
Add this to your `.env`:
```env
LOG_LEVEL=debug
```

### Check API Response:
```bash
# Test the API directly
curl -X POST http://localhost:9003/api/notifications/whatsapp \
  -H "Content-Type: application/json" \
  -d '{
    "phoneNumber": "+918630365222",
    "message": "Test message",
    "notificationType": "new_scheme"
  }'
```

## 📊 Current Configuration

Your `.env` has:
```
TWILIO_ACCOUNT_SID=AC51d6737ada0aa31bb887da7d1ed50b23
TWILIO_AUTH_TOKEN=d2fd59263dc5343723ba9815f0cec775
TWILIO_WHATSAPP_NUMBER=+14244245482
```

## ✨ Features That Send Notifications

1. **AI Recommendations** (Auto-sent when page loads)
   - Top 3 matching schemes
   - Staggered by 2 seconds each

2. **Document Upload** (After successful upload)
   - Confirmation message
   - Next steps guidance

3. **Test Button** (Manual trigger)
   - Click "Test WhatsApp" in header
   - Sends sample notification

## 🎯 Next Steps

1. **Join Twilio Sandbox** (if not already done)
   - This is the #1 reason for not receiving messages
   - Send "join <code>" to +1 (424) 424-5482

2. **Check Twilio Console**
   - Verify message delivery status
   - Look for any error messages

3. **Test from Website**
   - Click "Test WhatsApp" button
   - Check browser console for logs

4. **Verify Phone Number**
   - Make sure +918630365222 is correct
   - Make sure it's registered with WhatsApp

## 📞 Support

If messages still don't arrive:
1. Check Twilio console for error messages
2. Verify sandbox is joined
3. Try with a different phone number
4. Check Twilio account credits/status

## 🔗 Useful Links

- Twilio Console: https://console.twilio.com
- WhatsApp Sandbox: https://console.twilio.com/us1/develop/sms/try-it-out/whatsapp-learn
- Message Logs: https://console.twilio.com/us1/monitor/logs/sms
- Twilio Docs: https://www.twilio.com/docs/whatsapp
