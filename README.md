# 🎥 QuickConnect – Real-Time Video Calling Application

QuickConnect is a browser-based video calling application that lets users join a room using a Room ID and communicate through live audio and video. It uses WebRTC for peer-to-peer media communication and the Agora Real-Time Messaging (RTM) SDK for room membership and exchange of WebRTC signaling messages.

## ✨ Features

- **Room-based joining:** Enter a Room ID on the lobby page to join a meeting.
- **Live video and audio:** Access the local camera and microphone through the browser's media APIs.
- **Peer-to-peer connection:** Establish a WebRTC connection with another participant.
- **Camera control:** Turn the camera on or off during a call.
- **Microphone control:** Mute or unmute the microphone.
- **Meeting link sharing:** Copy the current room URL to the clipboard.
- **Responsive interface:** Video and call controls adapt to smaller screens.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Layout and styling |
| JavaScript | Application behavior and call logic |
| WebRTC | Peer-to-peer audio/video transport |
| Agora RTM SDK 1.4.4 | Room membership and signaling messages |
| Bootstrap 5 | Responsive styling and UI utilities |
| Bootstrap Icons | Interface icons |

## 📁 Project Structure

```text
vcall-main/
├── index.html                 # Video-call interface
├── lobby.html                 # Room ID entry page
├── main.js                    # Agora RTM and WebRTC logic
├── main.css                   # Video-call page styles
├── lobby.css                  # Lobby page styles
├── agora-rtm-sdk-1.4.4.js     # Agora RTM SDK
├── icons/
│   ├── camera.png
│   ├── invite.png
│   ├── mic.png
│   └── phone.png
├── images/
│   └── Mesh, MCU, FSU.PNG
└── vercel.json                # URL rewrite configuration
```

## 🔄 How It Works

1. A user opens the lobby page and enters a Room ID.
2. The lobby redirects the browser to `index.html?room=ROOM_ID`.
3. The application reads the Room ID from the URL.
4. The Agora RTM client logs in and joins the corresponding channel.
5. The browser requests camera and microphone access.
6. When another user joins the channel, the application exchanges WebRTC offer, answer, and ICE-candidate messages through Agora RTM.
7. WebRTC establishes the peer-to-peer media connection and displays the remote video.
8. Users can toggle their camera or microphone and copy the current meeting URL.

## 🚀 Getting Started

### 📋 Prerequisites

- A modern browser with WebRTC support, such as Google Chrome, Microsoft Edge, or Firefox.
- A working camera and microphone.
- An Agora project and its App ID.
- A local web server for development.

### 📥 1. Download or Clone the Project

Download and extract the project, or clone the repository:

```bash
git clone <your-repository-url>
cd vcall-main
```

Replace `<your-repository-url>` with the URL of your repository.

### 🔑 2. Configure Your Agora App ID

Open `main.js` and find the `APP_ID` configuration:

```javascript
let APP_ID = "";
```

Add your own Agora App ID between the quotation marks.

**How to get your Agora App ID:**

1. Visit the [Agora Console](https://console.agora.io/).
2. Sign in or create an Agora account.
3. Create a new project.
4. Open the project details.
5. Copy the App ID.
6. Paste it into `main.js`, as shown below.

```javascript
let APP_ID = "YOUR_AGORA_APP_ID";
```

Replace `YOUR_AGORA_APP_ID` with the App ID copied from the Agora Console.

**Note:** Do not publish your Agora App Certificate, private credentials, or server secrets in frontend JavaScript or a public repository. If your Agora project requires authentication, generate the required token on a secure backend and provide it to the application. The current implementation uses a null RTM token, so tokenless access must be permitted by the Agora project configuration for this setup to work.

### 💻 3. Run the Application Locally

Run the project through a local web server instead of opening the HTML file directly.

If Python is installed, open a terminal in the project directory and run:

```bash
python -m http.server 8000
```

Then open this address in your browser:

```text
http://localhost:8000/lobby.html
```

Allow camera and microphone permissions when the browser asks.

### 📞 4. Join a Video Call

1. Open the lobby page.
2. Enter a Room ID, for example `meeting123`.
3. Select **Join Room**.
4. Share the meeting URL with the other participant.
5. The other participant should open the same URL to join the same room.

Both participants must use the same Room ID.

## 📝 Important Implementation Notes

- The current interface uses local and remote video elements and is intended as a **one-to-one video calling prototype**, not a complete multi-party conferencing system.
- Agora RTM is used for signaling and room membership. WebRTC carries the audio and video media between participants.
- The WebRTC configuration uses public STUN servers. No TURN server is configured. Some networks and firewalls may require a TURN server for reliable connectivity.
- The Agora App ID must be configured in `main.js` before running the application.
- The project does not include a backend for user accounts, room authorization, or secure token generation.
- The leave-call navigation should be enhanced to close the peer connection and stop local camera and microphone tracks before leaving the page.
- The Agora RTM SDK is included in the project, so a separate npm installation is not required for the current static implementation.
- Bootstrap resources are loaded from CDNs and require an internet connection.

## 🔮 Future Improvements

- Add secure server-side Agora token generation.
- Configure a TURN server to improve connectivity across restrictive networks.
- Clean up peer connections and stop local media tracks when a user leaves.
- Add clear connection, permission, and call-status messages.
- Add room access controls and participant validation.
- Extend the interface and connection management to support multiple participants.
- Add automated tests and cross-browser testing.

## 👩‍💻 Author

**Mohanadevi K**

- GitHub: [https://github.com/mohanadevi-k](https://github.com/mohanadevi-k)
- Email: [mohanadevik04@gmail.com](mailto:mohanadevik04@gmail.com)

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.
