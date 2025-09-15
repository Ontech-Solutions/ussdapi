# USSD App API

Simple API for building and testing USSD applications.

## Base URL
```
http://102.23.120.249:35000/api/v1
```

## Authentication
Use your provided API key in all requests:
```
Authorization: Bearer <your_api_key>
```

---

## USSD Applications

### Create USSD App
**POST** `/apps`

```json
{
  "name": "My Banking App",
  "description": "Mobile banking services",
  "webhook_url": "https://myapi.com/ussd-webhook"
}
```

**Response:**
```json
{
  "app_id": "app_12345",
  "name": "My Banking App",
  "webhook_url": "https://myapi.com/ussd-webhook",
  "shortcode": "*388*123#",
  "status": "active"
}
```

### List Your Apps
**GET** `/apps`

```json
[
  {
    "app_id": "app_12345",
    "name": "My Banking App",
    "shortcode": "*388*123#",
    "status": "active",
    "sessions_today": 450
  }
]
```

### Get App Details
**GET** `/apps/{app_id}`

```json
{
  "app_id": "app_12345",
  "name": "My Banking App",
  "webhook_url": "https://myapi.com/ussd-webhook",
  "shortcode": "*388*123#",
  "status": "active",
  "total_sessions": 15420,
  "created_at": "2025-01-15T10:00:00Z"
}
```

### Update App
**PUT** `/apps/{app_id}`

```json
{
  "name": "Updated Banking App",
  "webhook_url": "https://myapi.com/new-webhook"
}
```

### Delete App
**DELETE** `/apps/{app_id}`

---

## Testing

### Test USSD Flow
**POST** `/test`

```json
{
  "app_id": "app_12345",
  "phone": "260970000001",
  "input": "1"
}
```

**Response:**
```json
{
  "session_id": "test_session_abc",
  "message": "Welcome to Banking\n1. Check Balance\n2. Send Money\n0. Exit",
  "action": "input"
}
```

### Continue Test Session
**POST** `/test`

```json
{
  "session_id": "test_session_abc",
  "input": "1"
}
```

**Response:**
```json
{
  "session_id": "test_session_abc",
  "message": "Your balance is K1,250.00",
  "action": "end"
}
```

---

## Your Webhook

### Request Format (What you receive)
```json
{
  "session_id": "usr_session_12345",
  "phone": "260970000001",
  "input": "1",
  "shortcode": "388123",
  "network": "mtn",
  "new_session": true
}
```

### Response Format (What you return)
```json
{
  "message": "Enter your PIN:",
  "action": "input"
}
```

**Actions:**
- `"input"` - Wait for user input
- `"end"` - End session

### Example Implementation

**Python/Flask:**
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/ussd-webhook', methods=['POST'])
def ussd_handler():
    data = request.json
    
    phone = data['phone']
    input_text = data['input']
    new_session = data['new_session']
    
    if new_session:
        return jsonify({
            "message": "Welcome!\n1. Balance\n2. Transfer\n0. Exit",
            "action": "input"
        })
    
    if input_text == "1":
        balance = get_user_balance(phone)
        return jsonify({
            "message": f"Balance: K{balance}",
            "action": "end"
        })
    
    elif input_text == "2":
        return jsonify({
            "message": "Enter recipient number:",
            "action": "input"
        })
    
    return jsonify({
        "message": "Invalid option",
        "action": "end"
    })
```

**Node.js/Express:**
```javascript
app.post('/ussd-webhook', (req, res) => {
    const { phone, input, new_session } = req.body;
    
    if (new_session) {
        return res.json({
            message: "Welcome!\n1. Balance\n2. Transfer\n0. Exit",
            action: "input"
        });
    }
    
    switch(input) {
        case "1":
            const balance = getUserBalance(phone);
            return res.json({
                message: `Balance: K${balance}`,
                action: "end"
            });
        
        case "2":
            return res.json({
                message: "Enter recipient number:",
                action: "input"
            });
        
        default:
            return res.json({
                message: "Invalid option",
                action: "end"
            });
    }
});
```

---

## USSD Flow Example

**User dials:** `*388*123#`

**1st Request to your webhook:**
```json
{
  "session_id": "sess_001",
  "phone": "260970000001",
  "input": "",
  "new_session": true
}
```

**Your response:**
```json
{
  "message": "Welcome to Banking\n1. Balance\n2. Transfer\n0. Exit",
  "action": "input"
}
```

**User presses:** `1`

**2nd Request:**
```json
{
  "session_id": "sess_001",
  "phone": "260970000001",
  "input": "1",
  "new_session": false
}
```

**Your response:**
```json
{
  "message": "Your balance is K1,250.00\nThank you!",
  "action": "end"
}
```

---

## Error Responses

```json
{
  "error": "invalid_webhook_url",
  "message": "Webhook URL is not reachable"
}
```

**Common Errors:**
- `app_not_found` - App ID doesn't exist
- `invalid_webhook_url` - Webhook URL unreachable
- `webhook_timeout` - Webhook took too long to respond
- `invalid_response` - Webhook returned invalid format

---

## Testing Tips

1. **Start Simple:** Begin with a basic menu and one option
2. **Test Edge Cases:** Empty input, invalid options, long sessions
3. **Check Timeouts:** Ensure webhook responds within 30 seconds
4. **Validate Format:** Always return `message` and `action` fields
5. **Handle Networks:** Test with different network codes (mtn, airtel)

---

## cURL Examples

**Create App:**
```bash
curl -X POST http://102.23.120.249:35000/api/v1/apps \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Banking App",
    "webhook_url": "https://myapi.com/ussd"
  }'
```

**Test USSD:**
```bash
curl -X POST http://102.23.120.249:35000/api/v1/test \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "app_id": "app_12345",
    "phone": "260970000001",
    "input": ""
  }'
```
