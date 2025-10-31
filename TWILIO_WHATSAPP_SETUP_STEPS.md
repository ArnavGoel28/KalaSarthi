# 🚀 Twilio WhatsApp Setup - Step by Step

## ⚠️ Current Issue
Your Twilio credentials are configured, but WhatsApp messaging isn't enabled yet. You need to join the Twilio Sandbox.

---

## 📱 Quick Setup (5 Minutes)

### Step 1: Join Twilio WhatsApp Sandbox

1. **Open WhatsApp** on your phone (+918630365222)

2. **Add Twilio's WhatsApp number** as a contact:
   ```
   +1 415 523 8886
   ```

3. **Send this message** to that number:
   ```
   join <your-code>
   ```
   
   **To find your code:**
   - Go to: https://console.twilio.com/us1/develop/sms/try-it-out/whatsapp-learn
   - Look for "Your Sandbox" section
   - You'll see something like: "join happy-tiger" or "join blue-elephant"
   - Send that exact message to +1 415 523 8886

4. **Wait for confirmation**
   - You'll receive a message: "Joined happy-tiger"
   - Now you're connected!

---

### Step 2: Update Your .env File

Replace the WhatsApp number with the Twilio Sandbox number:

```env
TWILIO_ACCOUNT_SID=AC51d6737ada0aa31bb887da7d1ed50b23
TWILIO_AUTH_TOKEN=d2fd59263dc5343723ba9815f0cec775
TWILIO_WHATSAPP_NUMBER=+14155238886
```

**Note**: Change from `+14244245482` to `+14155238886` (Twilio Sandbox number)

---

### Step 3: Test Again

Run the test script:
```bash
node scripts/test-whatsapp.js
```

You should receive a WhatsApp message on +918630365222! 🎉

---

## 🔍 Alternative: Check Your Twilio Console

### Option A: Use Twilio Console Directly

1. Go to: https://console.twilio.com/us1/develop/sms/try-it-out/whatsapp-learn

2. In the "Send a Message" section:
   - **To**: +918630365222
   - **Message**: Your test message
   - Click "Send Message"

3. Check your WhatsApp!

---

### Option B: Enable WhatsApp for Your Number

If you want to use your own number (+14244245482) instead of sandbox:

1. Go to: https://console.twilio.com/us1/develop/sms/senders/whatsapp-senders

2. Click "Request to enable WhatsApp"

3. Follow the approval process (takes 1-2 days)

4. Once approved, you can use your number

**Cost**: ~$0.005 per message (Sandbox is FREE)

---

## 🎯 Quick Test Commands

### Test 1: Using Twilio Console
```
1. Go to: https://console.twilio.com/us1/develop/sms/try-it-out/whatsapp-learn
2. Send test message to +918630365222
3. Check WhatsApp
```

### Test 2: Using Our Script
```bash
node scripts/test-whatsapp.js
```

### Test 3: Using API Endpoint
```bash
# Start your dev server first
npm run dev

# Then visit:
http://localhost:9003/api/notifications/whatsapp?phone=+918630365222
```

---

## ✅ Checklist

- [ ] Joined Twilio WhatsApp Sandbox (sent "join <code>" message)
- [ ] Received confirmation from Twilio
- [ ] Updated .env with sandbox number (+14155238886)
- [ ] Ran test script
- [ ] Received WhatsApp message on +918630365222

---

## 🐛 Troubleshooting

### Error: "Could not find a Channel"
**Solution**: You haven't joined the sandbox yet. Send "join <code>" to +1 415 523 8886

### Error: "Recipient not in sandbox"
**Solution**: Make sure +918630365222 has joined the sandbox

### Error: "Authentication failed"
**Solution**: Check your Account SID and Auth Token in .env

### No message received
**Solution**: 
1. Check WhatsApp is working
2. Verify phone number format (+918630365222)
3. Check Twilio console logs

---

## 📞 Your Configuration

```
Account SID: AC51d6737ada0aa31bb887da7d1ed50b23
Phone Number: +918630365222
Sandbox Number: +14155238886
```

**Next Step**: Join the sandbox by sending "join <code>" to +1 415 523 8886 on WhatsApp!

---

## 🎉 Once Working

After setup, you can:
1. Click "Test WhatsApp" button in UI
2. Receive automatic scheme notifications
3. Get document reminders
4. Receive deadline alerts

All messages will come to +918630365222! 📱
