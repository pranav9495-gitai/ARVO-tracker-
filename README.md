# ARVO-tracker-
Helps you track your orders and assist you with a Ai chat bot
echo "# ARVO-tracker-" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/pranav9495-gitai/ARVO-tracker-.git
git push -u origin main// ARVO labs - Tracking MVP (React) // Single-file React component (default export) // Mobile-first PWA-ready tracking app prototype // Built for rapid preview and local testing. Uses 17Track iframe widget for live tracking (no API key required).

/* USAGE

1. Create a React app (Vite recommended): npm create vite@latest arvo-tracker --template react cd arvo-tracker npm install


2. Replace src/App.jsx with this file's content.


3. Optional: install Tailwind or use the included minimal CSS in index.html.


4. Start dev server: npm run dev



DEPLOY

Push to GitHub and deploy with Vercel or Netlify (free tiers).

To make it installable as a PWA, add a manifest.json and a simple service worker (instructions below).


BRAND

Name: ARVO labs

Colors: Black (#000000), White (#FFFFFF), Accent Blue (#00AEEF)


NOTE: This prototype includes a chat UI (ARVO Assist) that currently simulates AI replies locally. To integrate a live AI chatbot, connect the Chat component to your chosen backend (OpenAI, Hugging Face, Botpress, etc.). */

import React, { useState, useEffect, useRef } from "react";

const BRAND = { name: "ARVO labs", accent: "#00AEEF", black: "#000000", white: "#ffffff", };

export default function App() { const [tracking, setTracking] = useState(""); const [iframeKey, setIframeKey] = useState(Date.now()); const [showChat, setShowChat] = useState(false);

// For demo: simple simulated order sync (would be replaced by backend webhook) useEffect(() => { // no-op for now }, []);

const iframeSrc = tracking ? https://t.17track.net/en#nums=${encodeURIComponent(tracking)} : "https://t.17track.net/en";

return ( <div style={{ fontFamily: "Inter, system-ui, Arial" }}> <div style={{ minHeight: "100vh", background: BRAND.black, color: BRAND.white }}> <Header brand={BRAND} />

<main style={{ maxWidth: 720, margin: "0 auto", padding: 18 }}>
      <div
        style={{
          background: "#0f1724",
          borderRadius: 12,
          padding: 14,
          boxShadow: "0 6px 18px rgba(0,0,0,0.6)",
        }}
      >
        <h1 style={{ fontSize: 20, margin: 0, fontWeight: 700 }}>Track your order</h1>
        <p style={{ marginTop: 6, color: "#cbd5e1", fontSize: 13 }}>
          Enter your tracking number below and tap Track. Or paste it directly into the tracker window.
        </p>

        <form
          onSubmit={(e) => {
            e.preventDefault();
            setIframeKey(Date.now());
          }}
          style={{ display: "flex", gap: 8, marginTop: 12 }}
        >
          <input
            aria-label="Tracking number"
            value={tracking}
            onChange={(e) => setTracking(e.target.value)}
            placeholder="e.g. LP00451234CN"
            style={{
              flex: 1,
              padding: "10px 12px",
              borderRadius: 8,
              border: "1px solid #22303a",
              background: "#071018",
              color: "#fff",
            }}
          />

          <button
            type="submit"
            style={{
              background: BRAND.accent,
              color: BRAND.black,
              border: "none",
              borderRadius: 8,
              padding: "10px 14px",
              fontWeight: 600,
            }}
          >
            Track
          </button>
        </form>

        <div
          style={{
            marginTop: 14,
            height: 420,
            borderRadius: 10,
            overflow: "hidden",
            border: "1px solid rgba(255,255,255,0.04)",
            background: "#071018",
          }}
        >
          <iframe
            key={iframeKey}
            title="17Track embed"
            src={iframeSrc}
            width="100%"
            height="100%"
            frameBorder="0"
            sandbox="allow-scripts allow-same-origin allow-forms allow-popups"
          />
        </div>

        <div style={{ marginTop: 12, display: "flex", gap: 8, alignItems: "center" }}>
          <button
            onClick={() => setShowChat((s) => !s)}
            style={{
              background: "transparent",
              border: "1px solid rgba(255,255,255,0.06)",
              color: "#fff",
              padding: "8px 12px",
              borderRadius: 8,
            }}
          >
            {showChat ? "Close ARVO Assist" : "Open ARVO Assist"}
          </button>

          <a
            href="#"
            onClick={(e) => {
              e.preventDefault();
              window.open("https://yourstore.square.site", "_blank");
            }}
            style={{ color: BRAND.accent, textDecoration: "none", fontWeight: 600 }}
          >
            Visit Store
          </a>

          <a
            href="mailto:support@arvolabs.com"
            style={{ color: "#9aa4af", textDecoration: "none", marginLeft: "auto", fontSize: 13 }}
          >
            support@arvolabs.com
          </a>
        </div>
      </div>

      {/* Small FAQ / Info */}
      <div
        style={{
          marginTop: 14,
          padding: 12,
          borderRadius: 10,
          background: "#071018",
          color: "#cbd5e1",
          fontSize: 13,
        }}
      >
        <strong>How it works:</strong>
        <ol style={{ marginTop: 8, marginLeft: 16 }}>
          <li>Paste your tracking number and click Track.</li>
          <li>ARVO pulls live tracking from global carriers via 17Track.</li>
          <li>If ARVO Assist can't answer, click Contact Support to reach a human.</li>
        </ol>
      </div>
    </main>

    {/* Chat component floating */}
    <div style={{ position: "fixed", right: 16, bottom: 16 }}>
      <ChatWidget visible={showChat} accent={BRAND.accent} brand={BRAND} />
    </div>

    <Footer brand={BRAND} />
  </div>
</div>

); }

function Header({ brand }) { return ( <header style={{ display: "flex", alignItems: "center", justifyContent: "space-between", padding: "12px 18px", borderBottom: "1px solid rgba(255,255,255,0.03)", background: "#000", }} > <div style={{ display: "flex", alignItems: "center", gap: 12 }}> <div style={{ width: 44, height: 44, borderRadius: 8, background: brand.accent, display: "flex", alignItems: "center", justifyContent: "center" }}> <svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"> <rect width="24" height="24" rx="4" fill="white" /> <circle cx="15" cy="7" r="3" fill="#00AEEF" /> </svg> </div>

<div>
      <div style={{ fontWeight: 700 }}>{brand.name}</div>
      <div style={{ fontSize: 12, color: "#9aa4af" }}>Effortless Shopping Experience</div>
    </div>
  </div>

  <div style={{ color: "#9aa4af", fontSize: 13 }}>ARVO Tracking</div>
</header>

); }

function Footer({ brand }) { return ( <footer style={{ textAlign: "center", padding: 14, color: "#7b8790", fontSize: 12 }}> © {new Date().getFullYear()} {brand.name}. Tracking powered by 17Track. </footer> ); }

// ChatWidget: local simulated AI assistant. Replace sendMessage with API call for live AI. function ChatWidget({ visible, accent, brand }) { const [open, setOpen] = useState(visible); const [messages, setMessages] = useState([ { from: "bot", text: Hi! I'm ARVO Assist — paste your tracking number or ask about your order. }, ]); const [text, setText] = useState(""); const bottomRef = useRef(null);

useEffect(() => { setOpen(visible); }, [visible]);

useEffect(() => { if (bottomRef.current) bottomRef.current.scrollIntoView({ behavior: "smooth" }); }, [messages, open]);

const sendMessage = async () => { if (!text.trim()) return; const userMsg = { from: "user", text: text.trim() }; setMessages((m) => [...m, userMsg]); setText("");

// Simulated bot response logic (replace with real AI call)
setTimeout(() => {
  const reply = generateBotReply(userMsg.text);
  setMessages((m) => [...m, { from: "bot", text: reply }]);
}, 700);

};

return ( <div style={{ display: open ? "block" : "none", width: 340, maxWidth: "92vw" }}> <div style={{ background: "#0b1220", borderRadius: 12, overflow: "hidden", boxShadow: "0 8px 30px rgba(0,0,0,0.6)" }}> <div style={{ display: "flex", alignItems: "center", gap: 10, padding: 10, borderBottom: "1px solid rgba(255,255,255,0.03)" }}> <div style={{ width: 38, height: 38, borderRadius: 10, background: accent, display: "flex", alignItems: "center", justifyContent: "center" }}> <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"> <rect width="24" height="24" rx="4" fill="#fff" /> <path d="M6 12h12" stroke="#000" strokeWidth="1.5" strokeLinecap="round" /> </svg> </div> <div style={{ color: "#fff", fontWeight: 700 }}>ARVO Assist</div> <div style={{ marginLeft: "auto", fontSize: 12, color: "#9aa4af" }}> AI • Live support </div> </div>

<div style={{ maxHeight: 320, overflowY: "auto", padding: 12 }}>
      {messages.map((m, i) => (
        <div key={i} style={{ marginBottom: 10, display: "flex", justifyContent: m.from === "bot" ? "flex-start" : "flex-end" }}>
          <div style={{ background: m.from === "bot" ? "#071018" : accent, color: m.from === "bot" ? "#cbd5e1" : "#001" , padding: "10px 12px", borderRadius: 10, maxWidth: "78%" }}>
            {m.text}
          </div>
        </div>
      ))}
      <div ref={bottomRef} />
    </div>

    <div style={{ display: "flex", gap: 8, padding: 10, borderTop: "1px solid rgba(255,255,255,0.03)", background: "#061018" }}>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type your message or paste tracking ID"
        onKeyDown={(e) => { if (e.key === "Enter") sendMessage(); }}
        style={{ flex: 1, padding: "10px 12px", borderRadius: 8, border: "1px solid rgba(255,255,255,0.04)", background: "#071018", color: "#fff" }}
      />
      <button onClick={sendMessage} style={{ background: accent, border: "none", padding: "10px 12px", borderRadius: 8, fontWeight: 700 }}>
        Send
      </button>
    </div>

    <div style={{ padding: 8, fontSize: 12, color: "#8b98a4", display: "flex", gap: 8, borderTop: "1px solid rgba(255,255,255,0.02)" }}>
      <a href="mailto:support@arvolabs.com" style={{ color: "#9aa4af" }}>Contact human</a>
      <span style={{ marginLeft: "auto" }}>v1.0</span>
    </div>
  </div>

  <div style={{ marginTop: 8, display: "flex", justifyContent: "center" }}>
    <button onClick={() => setOpen(false)} style={{ background: "transparent", color: "#9aa4af", border: "none" }}>
      Close
    </button>
  </div>
</div>

); }

// Simple simulated bot replies before integrating a real AI model. function generateBotReply(userText) { const t = userText.toLowerCase(); if (t.includes("where") || t.includes("status") || t.includes("track")) { return "Paste your tracking number and I will fetch the latest status for you. Example: LP00451234CN"; } if (t.match(/^[a-z0-9]{8,}$/i)) { return "I tried fetching your tracking. If the tracker shows no result, the number may be new — try again in a few hours or contact support@arvolabs.com"; } if (t.includes("refund") || t.includes("return")) { return "Our refund policy: Contact support within 7 days of delivery with photos. We will assist with return or replacement."; } if (t.includes("hello") || t.includes("hi")) return "Hey! How can I help with your order today?"; return "Sorry, I didn't understand that. You can paste your tracking number or ask about refunds, delivery times, or contact support."; }