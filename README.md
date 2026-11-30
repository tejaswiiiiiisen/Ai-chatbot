# Isabella

A small, dependency-free browser chat assistant. The built-in replies work offline; speech recognition and spoken replies depend on the browser and its available voices.

## Run

Open `index.html` in a browser for text chat. For microphone access, run the local server from this folder:

```sh
node server.js
```

Then open <http://localhost:4173>. No packages or build step are needed. Use **Ctrl+C** in the terminal to stop the server.

Voice input uses the browser's Web Speech API, which is supported only in some browsers and may require microphone permission. Typing works without it. Isabella's answers are a small set of built-in responses; this page does not connect to an online AI service.
