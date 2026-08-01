For outlook:
    Steps
    1. Go to https://entra.microsoft.com
    2. Open Identity → Applications → App registrations
    3. Click New registration
    4. Enter app name, choose account type, and add your redirect URI, for example:
    http://localhost:5173/auth/outlook/callback
    or your production callback URL.
    5. After registering, open the app’s Overview page:
    Application (client) ID = client ID
    Directory (tenant) ID = tenant ID
    6. Go to Certificates & secrets → Client secrets → New client secret
    Copy the Value immediately. That is your client secret. You cannot see it again later.
    Go


Google:
    Steps: Will update ASAP
https://console.cloud.google.com/auth/audience?project=brave-idea-477605-h3&pli=1



{
	"iceServers": [
    {
      "urls": [
        "stun:stun.cloudflare.com:3478",
        "turn:turn.cloudflare.com:3478?transport=udp",
        "turn:turn.cloudflare.com:3478?transport=tcp",
        "turns:turn.cloudflare.com:5349?transport=tcp"
      ],
      "username": "xxxx",
      "credential": "yyyy",
    }
  ]
}


curl \
	-H "Authorization: Bearer b1ece0206e0c747dda850afd5c7df21dd5c2f7ab3a79cc1095f14d1a5effbf58" \
	-H "Content-Type: application/json" -d '{"ttl": 86400}' \
	https://rtc.live.cloudflare.com/v1/turn/keys/0d6df295ef4ee0ab43b6a9e28a503dd0/credentials/generate-ice-servers