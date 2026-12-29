# esim2sip plugin for Claude

esim2sip provides Mexico voice and VoLTE eSIM lines that register on your own PBX or SBC.
This plugin connects Claude to your esim2sip account so you can ask about your lines in
plain language, and adds two skills for the most common support jobs.

## What you can ask

- "Is the front desk line working?"
- "Why is my PBX not registering on line 204?"
- "Which lines have problems right now?"
- "How many minutes did each company use this month?"
- "How much data is left on Ana's eSIM?"
- "What did we pay in November, and is anything overdue?"

## What is included

| Part | What it does |
|---|---|
| esim2sip connector (remote MCP server) | Read access to your lines, registration status, health issues, usage, call history and billing, and a live SIP test against your PBX. |
| Skill `diagnose-line` | A step-by-step diagnosis of a line that is offline or will not register on the PBX, ending in a concrete fix. |
| Skill `account-health-review` | A short account report: problems, minutes against caps, balance, upcoming charges and unpaid invoices. |

The connector does not buy anything, does not change PBX settings and never returns eSIM
activation codes, QR codes, SIP passwords or card numbers. Those stay in the esim2sip console.

## Requirements

- An esim2sip account. You sign in with your normal esim2sip user; what Claude can see is
  limited to what your role can see in the console.
- Claude Code, or Claude on the web, desktop or mobile.

## Install

In Claude Code:

```
/plugin marketplace add ilinaya/esim2sip-mcp
/plugin install esim2sip@esim2sip
```

Then run `/mcp`, choose `esim2sip` and sign in. Your browser opens the esim2sip console,
where you choose which areas to share (lines, diagnostics, usage, call history, billing) and,
for account users, whether to limit access to one company.

In Claude on the web, desktop or mobile, add the esim2sip connector from the connectors
directory, or add a custom connector with this address:

```
https://mcp.esim2sip.io/mcp
```

## Permissions

| Area | What Claude can do | Who can grant it |
|---|---|---|
| Lines | See lines, registration status, eSIM state, data left, health issues and SIP test results | Any user, for the companies they can see |
| Diagnostics | Run a SIP registration test against your PBX | Account users and company administrators |
| Usage | See minutes used per company and month | Any user |
| Call history | See calls of a line, including the numbers called | Any user |
| Billing | See balance, upcoming charges, invoices and payments | Account owner and account members |

You can disconnect at any time in the console under Settings, Security, Connected apps. The
account owner can see and disconnect the apps of every user of the account.

## Troubleshooting

| Problem | What to do |
|---|---|
| Sign-in page says the app is not allowed | Your account owner has limited or switched off app connections. Ask them to allow it in Settings, Security. |
| "Sign in again" on the approval page | Approving an app needs a sign-in within the last five minutes. Sign in again and approve. |
| A tool says an area was not granted | Disconnect and connect again, and tick the area on the approval page. |
| A billing question is refused | Billing is visible to the account owner and account members only. |
| "Too many requests" | Wait for the time given in the message. SIP tests share an hourly budget with the console. |
| Nothing works after a password change | Changing or resetting your password disconnects every app. Connect again. |

## Privacy

Data returned by the connector is sent to Claude at your request and is handled under your
agreement with Anthropic. esim2sip records which tool was called, when and by which connected
app, and does not receive or store your conversation. Privacy notice:
https://esim2sip.io/privacy/

## Support

https://esim2sip.io/support or hello@esim2sip.io

## License

MIT, see `LICENSE`. The license covers this plugin (manifests and skills), not the esim2sip
service.
